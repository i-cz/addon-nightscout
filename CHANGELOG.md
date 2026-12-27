# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## v15.0.9-custom+1
- Update Nightscout from 15.0.2 to 15.0.9
- Node.js 22 instead of 14 (Nightscout 15.0.9 requires Node.js 20 or newer)
- aarch64 base image ubuntu-base 6.2.1 (Ubuntu 18.04) → 8.1.1 (Ubuntu 20.04);
  Node.js 22 needs glibc 2.28 or newer
- aarch64 only: amd64 removed from the add-on, build config and workflows
- Dependencies installed with `npm ci` from the upstream lockfile at build
  time; no more `npm install` at every start
- New option `display_units` (`mmol` or `mg/dl`); default display units are
  mmol/L (`DISPLAY_UNITS=mmol` in the image)

## v15.0.2-custom+1
- Customized build with support for Glooko and LibreLinkUp

## v1.2.0
- Update Nightscout from 14.0.4 to 14.2.2
- Update base images
- Update dependencies
- Remove unsupported architectures (armv7 and i386)

## [Unreleased]
- Run Nightscout inside a Home Assistant Add-on