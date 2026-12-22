# ddbdrupal Helm-Chart

Installiert Drupal mit MariaDB und Redis auf OpenShift oder Kubernetes.

```sh
helm upgrade --install RELEASE . \
  --namespace RELEASE \
  --values UMGEBUNGSDATEI
```

Auf Kubernetes zusätzlich `values-kubernetes.yaml` zuletzt laden.

Beispiel für DDBgo Test auf OpenShift:

```sh
helm upgrade --install ddbgo-t . \
  --namespace ddbgo-t \
  --create-namespace \
  --values values-ddbgo-test.yaml \
  --atomic \
  --timeout 15m
```

## Rolling Updates

Bei `ReadWriteMany` (OpenShift-Standard) startet Drupal einen zusätzlichen Pod.
Erst wenn dieser bereit ist, fährt Kubernetes einen alten Pod herunter.
Beide Versionen greifen dabei auf dieselben Dateien und dieselbe Datenbank zu.
Prüfe vor allem bei aktivierten `drupal.startup`-Aktionen, ob die alte Version
mit den Änderungen der neuen Version weiterarbeiten kann.

Ohne `ReadWriteMany`, etwa mit `values-kubernetes.yaml`, fährt Kubernetes
zuerst den alten Pod herunter. Bei einer Replik entsteht eine Unterbrechung.
Helm berücksichtigt den Zugriffsmodus vorhandener PVCs, wenn es sie im Cluster
lesen kann. Bei einem offline gerenderten `existingClaim` plant das Chart
vorsorglich keinen zusätzlichen Pod ein.

MariaDB und Redis verwenden ebenfalls `RollingUpdate`. Beide StatefulSets
haben jeweils nur eine Replik und sind während ihres Neustarts nicht verfügbar.

## Weitere Informationen

- [Konfigurationswerte](values.yaml)
- [Passwörter verwalten](PASSWORDS.md)
