# DSGVO snippet for Leaflet Map and its Extensions

Contributors: hupe13  
Tags: dsgvo, gdpr, leaflet  
Tested up to: 7.0  
Stable tag: 3.4  
Requires at least: 6.2  
Requires PHP: 8.2  
License: GPLv2 or later  

Respect the DSGVO / GDPR when you use Leaflet Map and Extensions for Leaflet Map.

## Description

### GDPR

According to the GDPR, the user must actively agree if content is to be loaded from third-party servers.  
The WordPress plugins <a href="https://wordpress.org/plugins/leaflet-map/">Leaflet Map</a> and <a href="https://wordpress.org/plugins/extensions-leaflet-map/">Extensions for Leaflet Map</a> are loading content from the defined tile servers as well as unpkg.com.  
This plugin requests the user's permission to load the maps.  
You can customize the text and use it on your own responsibility.

The plugin supports <a href="https://wordpress.org/plugins/theme-translation-for-polylang/">Theme and plugin translation for Polylang (TTfP)</a>.

## Documentation

Documentation in <a href="https://leafext.de/doku/dsgvo/">German</a>, <a href="https://leafext.de/en/doku/dsgvo/">English</a> and an <a href="https://leafext.de/extra/dsgvo-example/">example</a>.

## Screenshots

1. Settings <br>![Settings](.wordpress-org/screenshot-1.png)
2. Frontend <br>![Frontend](.wordpress-org/screenshot-2.png)

## Installation

* Install and configure the plugin <a href="https://wordpress.org/plugins/leaflet-map/">Leaflet Map</a>.
* Install and configure the plugin <a href="https://wordpress.org/plugins/extensions-leaflet-map/">Extensions for Leaflet Map</a>.
* Then install this plugin.
* Go to Settings - Leaflet Map - Leaflet Map GDPR and get documentation and settings options.

## Frequently Asked Questions

**Is that enough to comply with the GDPR?**

* I don't know, ask a law expert.

## Changelog

### 3.4
* Tested up to WordPress 7.0
* PHPStan checks - a few issues have been fixed
* Fixed XSS Vulnerability

### Previous

[Changelog](https://github.com/hupe13/extensions-leaflet-map-dsgvo/blob/main/changes.md)
