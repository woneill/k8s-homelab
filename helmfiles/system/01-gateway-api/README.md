# Gateway API CRDs

The upstream v1.7.0 standard bundle is the `gateway-api` release in the
Traefik Helmfile. `needs` orders it before Traefik; `helm.sh/resource-policy:
keep` protects the shared resources on uninstall. Use the whole state rather
than selecting only Traefik.

```sh
helmfile -f helmfiles/system/02-traefik/helmfile.yaml diff
helmfile -f helmfiles/system/02-traefik/helmfile.yaml apply
```

If the bundle already exists outside Helm, confirm no other controller manages
it and review the upgrade guidance below before adopting it:

```sh
helmfile -f helmfiles/system/02-traefik/helmfile.yaml \
  -l name=gateway-api diff --take-ownership
helmfile -f helmfiles/system/02-traefik/helmfile.yaml \
  -l name=gateway-api apply --take-ownership
```

If Helm 4 reports server-side apply conflicts with the previous `kubectl` field
manager, retry the scoped adoption once with:

```sh
helmfile -f helmfiles/system/02-traefik/helmfile.yaml \
  -l name=gateway-api sync --take-ownership --sync-args='--force-conflicts'
```

After adoption, run the normal commands above without ownership flags.

Before upgrading existing CRDs, follow the [Gateway API upgrade guidance](https://gateway-api.sigs.k8s.io/guides/getting-started/#upgrading-gateway-api).
Update any `TCPRoute` manifests to `gateway.networking.k8s.io/v1`. Resolve
storage-version and field-ownership conflicts rather than deleting CRDs, which
would delete their custom resources too.
