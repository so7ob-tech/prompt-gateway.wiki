# Publishing

Prompt Gateway uses a controlled release flow so that every published build is tested, versioned, and traceable.

## Release flow

1. Open an issue for the change.
2. Create a feature branch from `develop`.
3. Run `npm test` and `npm run build`.
4. Open a pull request into `develop`.
5. Let GitHub Actions complete the **Build and test extension** check.
6. Merge into `develop`, then promote `develop` to `main` through a release pull request.
7. Create an annotated version tag and GitHub Release.

## Version rules

Keep the extension version synchronized in `package.json` and `public/manifest.json`. The tag must use the same version with a leading `v`. For example:

```text
package.json:        0.3.1
public/manifest.json: 0.3.1
git tag:             v0.3.1
```

Chrome Web Store requires every update to use a version greater than the currently published version.

## First Chrome Web Store upload

The first upload must be completed manually from the Chrome Developer Dashboard. Upload a ZIP whose root contains `manifest.json`, `index.html`, JavaScript bundles, and the `icons/` directory. Do not include a development-only `key` field in the first-upload manifest.

Complete the Store listing, privacy disclosures, distribution settings, and review submission. Chrome Web Store creates the extension ID when the first item is created.

## Automated updates

After the first item exists, GitHub Actions can upload and publish subsequent versions through the Chrome Web Store API. Store the API credentials only as GitHub Actions secrets:

- `CWS_CLIENT_ID`
- `CWS_CLIENT_SECRET`
- `CWS_REFRESH_TOKEN`
- `CWS_PUBLISHER_ID`
- `CWS_EXTENSION_ID`

The publishing workflow should trigger on a published GitHub Release, rebuild the release tag, verify the version, package the contents of `dist/` directly, upload the ZIP, and submit it for publication.

Never commit OAuth secrets, refresh tokens, or private signing material to the repository.

## Release checklist

- [ ] All changes are merged into `main`.
- [ ] `package.json` and `public/manifest.json` have the release version.
- [ ] `npm ci` completes successfully.
- [ ] `npm run build` completes successfully.
- [ ] `npm test` passes.
- [ ] The ZIP contains `manifest.json` at its root.
- [ ] The Chrome Web Store listing and privacy information are current.
- [ ] The release notes describe user-visible changes.
- [ ] The GitHub Release is published only after the tag is pushed.

## Related documentation

- [Home](https://github.com/so7ob-tech/prompt-gateway/wiki/Prompt-Gateway)
- [Development](https://github.com/so7ob-tech/prompt-gateway/wiki/Development)
- [Privacy and permissions](https://github.com/so7ob-tech/prompt-gateway/wiki/Privacy-and-permissions)