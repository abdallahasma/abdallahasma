# Pipelines DevSecOps : Trivy et OWASP ZAP

## Contexte
Mise en place de pipelines qui intègrent des contrôles de sécurité à chaque livraison de l'application web.

## Réalisation
Pipelines DevSecOps réalisés :
- **Test-QA** : clone → incrément de version → build → **scan Trivy** (rapport JSON archivé) → push Nexus → déploiement Kubernetes → **scan dynamique OWASP ZAP**.
- **DAST-OWASP-ZAP** : déploiement de l'outil ZAP sur Kubernetes.
- **Devsecops-PROD** : construction et publication des images de production dans Nexus.

## Technologies
Jenkins, Trivy (vulnérabilités des images), OWASP ZAP (DAST), Docker, Nexus, Kubernetes

## Ce que j'en retiens
- **Trivy** analyse l'image *avant* déploiement (vulnérabilités connues des paquets) ; **ZAP** attaque l'application *déployée* (failles web : XSS, en-têtes manquants…). Les deux sont complémentaires.
- Archiver le rapport Trivy dans Jenkins garde une trace de chaque build pour les audits.

## Captures
![test qa complet](captures/01-test-qa-complet.png)

![dast owasp zap](captures/02-dast-owasp-zap.png)

![devsecops prod](captures/03-devsecops-prod.png)
