<a href="https://mave.io">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/mave-logo-white.svg">
    <img src="docs/images/mave-logo.svg" alt="Mave" width="183">
  </picture>
</a>

# Mave for Drupal

### Your video library in Drupal

Browse, upload and embed Mave videos through Drupal Media Library and CKEditor 5.
Videos stay in Mave; Drupal stores the references you choose for your content.

[Installation](#installation) · [Add a video](#add-a-video) ·
[Drupal.org project](https://www.drupal.org/project/mave)

## From library to page

- **Browse** the Mave library with folders first, search, and video previews.
- **Upload** directly to Mave and follow upload and processing progress.
- **Embed** through Media Library and preview the video in CKEditor 5.
- **Customize** the player theme and color globally or per video.

<table>
  <tr>
    <td width="50%">
      <strong>Browse and select videos</strong><br>
      <a href="docs/images/drupal-library.png"><img src="docs/images/drupal-library.png" alt="Mave library in Drupal: folders, The Alps, Whales and Craftsmanship, with The Alps selected." width="440"></a>
    </td>
    <td width="50%">
      <strong>Preview inside CKEditor</strong><br>
      <a href="docs/images/drupal-editor.png"><img src="docs/images/drupal-editor.png" alt="Drupal's content editor with The Alps embedded in an example article." width="440"></a>
    </td>
  </tr>
</table>

## Requirements

Requires Drupal 11 or 12 and a Mave installation with an API key. Drupal 11
requires PHP 8.3 or newer; Drupal 12 requires PHP 8.5 or newer.
The module enables its core Media, Media Library and CKEditor 5 dependencies.

## Installation

From your Drupal project's root directory:

```sh
composer require 'drupal/mave:^1.0'
drush en mave -y
drush cr
```

## Configuration

1. Open **Configuration → Media → Mave Video** and configure the connection.
2. Grant editors the Mave browse/upload permissions and relevant media permissions.
3. Add **Media Library** to your CKEditor 5 toolbar, enable **Embed media** in the
   text format, and allow the **Mave Video** media type.

The API key stays on the Drupal server. Browser components, videos and playback
analytics use the configured Mave services. See [configuration and data flow](docs/configuration.md)
for endpoint overrides, key storage and self-hosting.

## Add a video

In CKEditor, choose **Insert Media → Mave Video**, select a video, and choose
**Continue → Insert video**. You can also add a Mave Video from the Media
administration page and reuse it across your content.

## Contributing and security

See [CONTRIBUTING.md](CONTRIBUTING.md) for tests and development.
Report vulnerabilities privately as described in [SECURITY.md](SECURITY.md).

## License

Copyright (c) mave.io B.V. [GPL-2.0-or-later](https://www.gnu.org/licenses/old-licenses/gpl-2.0.html).
Drupal.org adds `LICENSE.txt` to release packages.
External components and trademarks retain their own terms; see
[third-party notices](THIRD_PARTY_NOTICES.md).
