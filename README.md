# Gofile Enhanced

Batch-download GoFiles. Folder download.
Automatically bypass high traffic alert.
Built-in support for download managers including
[AB Download Manager](https://github.com/amir1376/ab-download-manager),
[Aria2](https://github.com/aria2/aria2),
[Internet Download Manager](https://www.internetdownloadmanager.com/)
and
[Mister Download Manager](https://github.com/anefzaoui/misterdownloadmanager).

![cover](https://github.com/user-attachments/assets/b6831bfa-6838-412e-b71a-a1ed802ecee8)

[GitHub](https://github.com/ewigl/gofile-enhanced) |
[Greasy Fork](https://greasyfork.org/scripts/515250)

## Usage

Install this script via script manager like
[Violentmonkey](https://github.com/violentmonkey/violentmonkey),

On the Gofile page, **Select** at least one file,

Click Download button provided by this script,

and select the download method you prefer.

Configs (for ABDM and Aria2) can be accessed by clicking the gear icon next to the download button.

![usage](https://github.com/user-attachments/assets/36378f19-9966-414d-a344-82845a3087d0)

## Download Methods

| Method | Folder Download |                                                                                                                 Note                                                                                                                  |
| :----: | :-------------: | :-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------: |
| Direct |       ❌        |                             Multiple tabs will be opened at once, so not recommended when there are too many files. You need to open Gofile Site Settings, grant the "Pop-ups and redirects" permission.                              |
|  ABDM  |       ✅        | Make sure to configure the ABDM port and apiKey. Since `v1.11.2`, ABDM [requires apiKey MANDATORY for download requests](https://github.com/amir1376/ab-download-manager/pull/1512/changes/8b492cf797d2d332fb4b5cb4e953351abda6c209). |
| Aria2  |       ✅        |                                                                                   You need to properly configure the Aria2 RPC address and secret.                                                                                    |
|  IDM   |       ❌        |                                                                 Exports a ".ef2" file. In IDM, go to Tasks → Import → From "IDM export file" → Select the .ef2 file.                                                                  |
|  MDM   |       ❌        |                                                                                Same as IDM. ef2 file exported by "IDM Methods" can be imported to MDM.                                                                                |

## About Configs

Grant site permissions:

![direct](https://github.com/user-attachments/assets/4676339f-f33f-46e1-92a0-08bb2d65a9c1)

Configure ABDM port and apiKey:

![abdm](https://github.com/user-attachments/assets/2db836ab-6f91-4a44-a35c-3c8cf57e8b4b)

## About Folder Download

Folder Download can only be used with ABDM and Aria2 now, and it is **still in the testing phase**.

You need to properly configure the download folder for ABDM or Aria2 (Absolute path, default path is `D:/Downloads`).
Avoid using directories that require administrator privileges (e.g., C: drive), as this may trigger an ABDM 500 error or cause downloads to fail.

If you did not set the download folder,
files may be downloaded to unexpected locations (usually the root directory of your download manager's or your drive's),
or just refuse to download.

![config](https://github.com/user-attachments/assets/0abb3628-a3aa-4765-ba17-c0a5d46f9946)

## Changelog

[CHANGELOG](https://github.com/ewigl/gofile-enhanced/blob/main/CHANGELOG.md)
