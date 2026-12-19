# AMP 2 Templates

Application templates for CubeCoders AMP 2.

## Usage

Add the repository as a template source in AMP (Configuration → Instance Deployment → Template Repositories):

```
yannickrast/amp-2-templates
```

Reload the source after a push and create a fresh instance. Existing instances keep their settings.

## Files

- `manifest.json`: repository metadata.
- `<template>.kvp`: main definition (Meta, App, Console, Limits).
- `<template>config.json`: settings shown in the AMP UI.
- `<template>metaconfig.json`: maps config file entries to settings.
- `<template>ports.json`, `<template>updates.json`: ports and update stages, when not inline in the `.kvp`.
- `<template>/`: extra files such as configs and scripts.

## Notes

- Never change `AppConfigId`.
- Keep JSON strict, no comments or trailing commas.
- Do not invent values; take them from the application's documentation.
- Test with a fresh instance after every push.

## Templates

- `star-wars-movie-battles-2`: STAR WARS: Movie Battles II
