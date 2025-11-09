# Storage System – HALO Project

Ce document décrit le **système de stockage des fichiers** du projet HALO, son fonctionnement actuel (stockage local) et la migration prévue vers **S3 / MinIO**.  
Ce mécanisme est utilisé pour le stockage des **rapports PDF**, **factures Stripe**, et futurs fichiers liés aux utilisateurs.

---

## 1. Contexte & Objectif

Le projet HALO génère différents fichiers :

- Rapports PDF (`/storage/reports/`)
- Factures Stripe (`/storage/invoices/`)
- Exports ou sauvegardes temporaires

Afin d'assurer une **meilleure scalabilité**, **résilience** et **compatibilité cloud**, le stockage évolue selon deux étapes :

| Étape | Description | Environnement |
|--------|--------------|----------------|
| Phase 1 | Stockage local simple (filesystem) | Local / Dev |
| Phase 2 | Migration vers S3 / MinIO via `StorageService` | Staging / Production |

---

## 2. Architecture du système

```
┌───────────────────────┐
│ ReportService         │
│  ├─ génère PDF        │
│  ├─ enregistre local  │
│  └─ appelle upload()  │
└────────────┬──────────┘
             │
┌────────────▼────────────┐
│ StorageService          │
│  ├─ upload(file, path)  │ → vers S3
│  ├─ delete(file)        │
│  ├─ getUrl(file)        │
│  └─ fallback local      │
└────────────┬────────────┘
             │
┌─────────▼────────┐
│ S3 / MinIO Bucket│
│ halo-reports     │
└──────────────────┘
```

Le `StorageService` agit comme **abstraction unifiée** :  
le reste du code (ReportService, PaymentService…) n'a pas besoin de connaître le type de stockage sous-jacent.

---

## 3. Configuration

### Fichier `.env`

```
STORAGE_DRIVER=local
STORAGE_PATH=/app/storage

S3_BUCKET=halo-reports
S3_ACCESS_KEY=your_minio_key
S3_SECRET_KEY=your_minio_secret
S3_ENDPOINT=http://minio:9000
S3_REGION=eu-west-1
S3_PUBLIC_URL=http://localhost:9000/halo-reports
```

### Paramètres Symfony (`config/services.yaml`)

```yaml
parameters:
  storage.driver: '%env(STORAGE_DRIVER)%'
  storage.path: '%env(STORAGE_PATH)%'
  s3.bucket: '%env(S3_BUCKET)%'
  s3.endpoint: '%env(S3_ENDPOINT)%'
  s3.access_key: '%env(S3_ACCESS_KEY)%'
  s3.secret_key: '%env(S3_SECRET_KEY)%'
  s3.region: '%env(S3_REGION)%'
```

---

## 4. Implémentation du StorageService

### Fichier `src/Service/StorageService.php`

```php
namespace App\Service;

use Aws\S3\S3Client;
use Psr\Log\LoggerInterface;

class StorageService
{
    private ?S3Client $s3 = null;
    private string $driver;
    private string $localPath;
    private string $bucket;

    public function __construct(LoggerInterface $logger)
    {
        $this->driver = $_ENV['STORAGE_DRIVER'] ?? 'local';
        $this->localPath = $_ENV['STORAGE_PATH'] ?? '/app/storage';
        $this->bucket = $_ENV['S3_BUCKET'] ?? 'halo-reports';

        if ($this->driver === 's3') {
            $this->s3 = new S3Client([
                'version' => 'latest',
                'region' => $_ENV['S3_REGION'] ?? 'eu-west-1',
                'endpoint' => $_ENV['S3_ENDPOINT'],
                'use_path_style_endpoint' => true,
                'credentials' => [
                    'key' => $_ENV['S3_ACCESS_KEY'],
                    'secret' => $_ENV['S3_SECRET_KEY'],
                ],
            ]);
        }
    }

    public function upload(string $localFile, string $remotePath): string
    {
        if ($this->driver === 'local') {
            return $this->saveLocal($localFile, $remotePath);
        }

        return $this->uploadS3($localFile, $remotePath);
    }

    private function saveLocal(string $file, string $path): string
    {
        $destination = $this->localPath . '/' . $path;
        copy($file, $destination);
        return $destination;
    }

    private function uploadS3(string $file, string $path): string
    {
        $this->s3->putObject([
            'Bucket' => $this->bucket,
            'Key' => $path,
            'SourceFile' => $file,
            'ACL' => 'private',
        ]);
        return $this->s3->getObjectUrl($this->bucket, $path);
    }

    public function getUrl(string $path): string
    {
        if ($this->driver === 'local') {
            return '/storage/' . $path;
        }

        return $_ENV['S3_PUBLIC_URL'] . '/' . $path;
    }
}
```

---

## 5. Utilisation dans les services

### Exemple – ReportService

```php
$pdfPath = $this->pdfGenerator->generate($report);
$remotePath = 'reports/' . $report->getFilename();

$url = $this->storage->upload($pdfPath, $remotePath);
$report->setPath($url);
```

### Exemple – PaymentService

```php
$invoicePath = $this->pdfGenerator->generateInvoice($payment);
$this->storage->upload($invoicePath, 'invoices/' . $payment->getId() . '.pdf');
```

---

## 6. Fallback & Résilience

Le système est conçu pour **ne jamais bloquer l'application** en cas d'échec de connexion à S3 :

| Scénario | Comportement |
|----------|--------------|
| S3 indisponible | Enregistre localement (`/storage/reports/`) |
| Upload échoué | Retente automatiquement 3 fois |
| Erreur fatale | Log dans `storage.log` + notification admin |
| Téléchargement | Si URL S3 indisponible, fallback local |

Fichier de log : `var/log/storage.log`

---

## 7. Intégration Docker (MinIO)

Le service **MinIO** est inclus dans le `docker-compose.yml` :

```yaml
minio:
  image: minio/minio
  container_name: halo_minio
  environment:
    MINIO_ROOT_USER: your_minio_key
    MINIO_ROOT_PASSWORD: your_minio_secret
  command: server /data
  ports:
    - "9000:9000"
  volumes:
    - ./storage/minio:/data
  restart: always
```

Dashboard accessible sur :  
http://localhost:9000

---

## 8. Migration planifiée vers S3

La migration complète se fera après validation des phases principales (Rapports, Paiements, IA).

| Étape | Description | État |
|-------|-------------|------|
| 1 | Stockage local (`/storage/reports`) | À faire |
| 2 | Ajout `StorageService` avec drivers | À faire |
| 3 | Configuration S3 / MinIO | À faire |
| 4 | Migration rapports & factures | À faire |
| 5 | Test upload / download |  À faire |
| 6 | Suppression du stockage local | En production |

---

## 9. Sécurité & Permissions

- Tous les fichiers sont privés par défaut sur S3.
- Téléchargement accessible uniquement via :
  - URL signée (pré-signée)
  - Ou backend proxy sécurisé (`/api/reports/{id}/download`)
- Aucun lien direct exposé publiquement.
- Les credentials S3 sont stockés uniquement dans les variables d'environnement.

---

## 10. Tests & Validation

Tests à effectuer avant mise en production :

- Génération de rapport → Upload automatique S3
- Téléchargement via backend → OK
- Simulation S3 down → fallback local OK
- Vérification des logs (`storage.log`)
- Accès public/privé selon configuration ACL

---

## 11. Extensions futures

- Génération d'URL signées temporaires (AWS SDK)
- Suppression automatique des anciens fichiers
- Versionning des fichiers (rapport hebdomadaire)
- Intégration CDN pour distribution rapide
- Compression automatique des PDF avant upload

---

**Projet HALO – Storage System (v1.0.0)**