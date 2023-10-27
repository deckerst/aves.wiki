# Protocols

- [Miracast](https://www.wi-fi.org/discover-wi-fi/miracast)
- [DLNA](https://www.dlna.org/)
- [Google Cast (proprietary)](https://developers.google.com/cast/)

# Implementations

Samsung `Smart View` uses Miracast.

Chromecast uses Google Cast.

# Terminology

[Mirroring v. cast](https://www.samsung.com/ca/support/mobile-devices/galaxy-phone-screen-mirroring-vs-casting/)

# Flutter packages

## Casting

### [cast](https://pub.dev/packages/cast)

- based on `bonsoir`
- ❌ unmaintained

### [dart_chromecast](https://pub.dev/packages/dart_chromecast)

- Google Cast
- ❌ unmaintained

### [flutter_cast_video](https://pub.dev/packages/flutter_cast_video)

- Google Cast
- ❌ unmaintained

## Service Discovery

### [bonsoir v3.0.0+1](https://pub.dev/packages/bonsoir)

- network discovery/broadcast
- ✅ active

### [multicast_dns v0.3.2+4](https://pub.dev/packages/multicast_dns)

- service discovery over multicast DNS (mDNS), Bonjour, and Avahi
- ✅ active, from flutter.dev

### [dlna v0.0.5](https://pub.dev/packages/dlna)

- DLNA DMC library
- ❌ unmaintained

### [discomposed v0.0.1-alpha03](https://pub.dev/packages/discomposed)

- service discovery via SSDP, MDS, NSD, UPNP, N-UPNP
- ❌ private repo
- ❌ need fork

### [upnp2 v3.0.11](https://pub.dev/packages/upnp2)

- service discovery via UPnP
- ❌ fails to find clients/services

### [upnp_client v0.0.7](https://pub.dev/packages/upnp_client)

- service discovery via UPnP
- full device info

### [dlna_dart v0.0.8](https://pub.dev/packages/dlna_dart)

- DLNA client


| Active Packages                                                   | Discovery | Actions | Hosting | Comment |
|-------------------------------------------------------------------|-----------|---------|---------|---------|
| [discomposed v0.0.1-alpha03](https://pub.dev/packages/discomposed)| ✅        | ❌       | ❌      ||
| [upnp2 v3.0.11](https://pub.dev/packages/upnp2)                   | ✅        | ✅       | ✅      |slow inconsistent discovery<br/>no preconfigured media actions|
| [upnp_client v0.0.7](https://pub.dev/packages/upnp_client)        | ✅        | ❌       | ❌      ||
| [dlna_dart v0.0.8](https://pub.dev/packages/dlna_dart)            | ✅        | ✅       | ❌      ||