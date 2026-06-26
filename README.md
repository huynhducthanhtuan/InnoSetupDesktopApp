# InnoSetupDesktopApp

A simple study project demonstrating how to package and distribute a .NET WPF application using **Inno Setup**.

## Purpose

This project was created for learning purposes to understand the installer creation process for Windows desktop applications, including:

- Publishing a WPF application
- Creating a Windows installer with Inno Setup
- Installing the application to `Program Files`
- Creating Desktop and Start Menu shortcuts
- Generating an uninstaller
- Packaging the application into a single `Setup.exe`

## Project Structure

```text
.
├── src/          # WPF application source code
├── publish/      # Published application output
├── installer/    # Inno Setup script and installer output
└── README.md
```

## Technologies

- .NET (WPF)
- [Inno Setup](https://jrsoftware.org/isdl.php)

## Disclaimer

This is a personal study project intended to explore how Inno Setup works with .NET desktop applications. It is **not** intended for production use.
