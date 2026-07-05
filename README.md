# Atelier Pratique — Création de Service et Route sur OpenShift

**Module 4 : Gestion des réseaux**  
**Niveau :** Débutant  
**Durée estimée :** 45 minutes

---

## Objectifs

À la fin de cet atelier, vous serez capable de :

- Comprendre l'architecture réseau d'OpenShift (OVS, SDN)
- Déployer une application avec plusieurs réplicas
- Créer un **Service** pour exposer les pods en interne
- Créer une **Route** pour exposer l'application vers l'extérieur
- Comprendre la différence entre ClusterIP, Service et Route

---

## Prérequis

- Avoir complété le Lab-1 (Build et Déploiement)
- `oc` CLI installé et connecté au cluster
- `docker` ou `podman` installé

---

## Architecture de l'atelier

```
Internet
    │
    ▼
[ Route ]  ← URL publique HTTPS (HAProxy Ingress)
    │
    ▼
[ Service: frontend-svc ]  ← ClusterIP, load balancing interne
    │         │
    ▼         ▼
[ Pod 1 ]  [ Pod 2 ]  ← 2 réplicas Nginx sur port 8080
```

> 💡 La **Route** est spécifique à OpenShift. Elle s'appuie sur HAProxy pour router le trafic externe vers un Service interne.

---

## Rappel théorique rapide

| Objet | Rôle |
|---|---|
| **OVS / OVN** | Réseau virtuel entre les pods (SDN d'OpenShift) |
| **Service** | Expose les pods en interne avec une IP stable (ClusterIP) |
| **Route** | Expose un Service vers l'extérieur avec une URL HTTP/HTTPS |

---

## Étape 1 — Créer le projet

```bash
oc new-project lab-reseau
```

---

## Étape 2 — Builder et pousser l'image

Placez-vous dans le dossier de l'application :

```bash
cd Lab-2/my-app
```

Récupérez l'adresse du registre interne :

```bash
REGISTRY=$(oc get route default-route -n openshift-image-registry --template='{{ .spec.host }}')
```

Connectez-vous au registre :

```bash
docker login -u $(oc whoami) -p $(oc whoami -t) $REGISTRY
```

Buildez et poussez l'image :

```bash
docker build -t $REGISTRY/lab-reseau/frontend:v1 .
docker push $REGISTRY/lab-reseau/frontend:v1
```

Vérifiez l'ImageStream créé :

```bash
oc get imagestream
```

---

## Étape 3 — Déployer l'application

Appliquez le manifest de déploiement :

```bash
oc apply -f ../manifests/deployment.yaml
```

Vérifiez que les **2 pods** démarrent bien :

```bash
oc get pods -l app=frontend
```

Attendez que les 2 pods soient en état `Running` :

```bash
oc get pods -w
```

> 💡 Remarquez que les 2 pods ont des noms différents mais le même label `app=frontend`. C'est ce label que le Service va utiliser pour les cibler.

---

## Étape 4 — Créer le Service

### Comprendre le fichier service.yaml

Ouvrez `manifests/service.yaml` :

```yaml
spec:
  selector:
    app: frontend      # ← cible tous les pods avec ce label
  ports:
    - port: 80         # ← port exposé en interne
      targetPort: 8080 # ← port réel du conteneur
  type: ClusterIP      # ← accessible uniquement dans le cluster
```

Appliquez le Service :

```bash
oc apply -f ../manifests/service.yaml
```

Vérifiez le Service créé :

```bash
oc get service frontend-svc
```

Inspectez les **Endpoints** (les IPs des pods ciblés) :

```bash
oc get endpoints frontend-svc
```

> 💡 Vous devriez voir **2 IPs** correspondant aux 2 pods. Le Service fait du load balancing entre eux automatiquement.

### Tester le Service en interne

Lancez un pod de test temporaire pour tester la connectivité interne :

```bash
oc run test-pod --image=curlimages/curl --rm -it --restart=Never -- \
  curl http://frontend-svc
```

> 💡 Le nom DNS `frontend-svc` fonctionne grâce au DNS interne d'OpenShift. Le nom complet est `frontend-svc.lab-reseau.svc.cluster.local`.

---

## Étape 5 — Créer la Route

### Comprendre le fichier route.yaml

Ouvrez `manifests/route.yaml` :

```yaml
spec:
  to:
    kind: Service
    name: frontend-svc   # ← Service cible
  port:
    targetPort: 8080
  tls:
    termination: edge    # ← HTTPS terminé au niveau du routeur
    insecureEdgeTerminationPolicy: Redirect  # ← HTTP redirigé vers HTTPS
```

Appliquez la Route :

```bash
oc apply -f ../manifests/route.yaml
```

Récupérez l'URL publique :

```bash
oc get route frontend-route
```

Testez l'accès depuis l'extérieur :

```bash
curl -L https://$(oc get route frontend-route --template='{{ .spec.host }}')
```

Ouvrez l'URL dans votre navigateur 🎉

---

## Étape 6 — Observer le load balancing

Faites plusieurs requêtes et observez les logs des 2 pods :

```bash
# Dans un terminal, envoyez 10 requêtes
for i in $(seq 1 10); do
  curl -s -o /dev/null https://$(oc get route frontend-route --template='{{ .spec.host }}')
done

# Vérifiez les logs de chaque pod
oc logs -l app=frontend --prefix=true
```

> 💡 Vous verrez que les requêtes sont distribuées entre les 2 pods par le Service.

---

## Étape 7 — Tester la résilience (Bonus)

Supprimez un pod manuellement :

```bash
# Récupérez le nom d'un pod
oc get pods -l app=frontend

# Supprimez-le
oc delete pod <nom-du-pod>
```

Observez ce qui se passe :

```bash
oc get pods -w
```

> 💡 OpenShift recrée automatiquement le pod supprimé pour maintenir 2 réplicas. Le Service continue de fonctionner sans interruption.

---

## Étape 8 — Route HTTP simple (sans TLS)

Créez une deuxième route sans TLS pour comparer :

```bash
oc expose service frontend-svc --name=frontend-route-http
oc get route frontend-route-http
```

Testez :

```bash
curl http://$(oc get route frontend-route-http --template='{{ .spec.host }}')
```

> 💡 En production, préférez toujours la Route avec TLS (`edge`, `passthrough`, ou `reencrypt`).

---

## Nettoyage

```bash
oc delete project lab-reseau
```

---

## Récapitulatif des concepts

```
Pod ──────────────────────────────────────────────────────────────────┐
  Label: app=frontend                                                  │
                                                                       │
Service (ClusterIP) ──────────────────────────────────────────────────┤
  selector: app=frontend                                               │
  DNS interne: frontend-svc.lab-reseau.svc.cluster.local              │
  Load balancing entre tous les pods matchant le selector              │
                                                                       │
Route ────────────────────────────────────────────────────────────────┘
  URL publique HTTPS
  HAProxy → Service → Pods
```

---

## Commandes de référence rapide

```bash
oc apply -f <fichier.yaml>              # Appliquer un manifest
oc get service                          # Lister les services
oc get endpoints <service>              # Voir les pods ciblés
oc get route                            # Lister les routes
oc expose service <nom>                 # Créer une route HTTP simple
oc run test --image=curlimages/curl ... # Pod de test temporaire
oc logs -l app=<label> --prefix=true    # Logs de tous les pods d'un label
oc delete pod <nom>                     # Supprimer un pod
```
