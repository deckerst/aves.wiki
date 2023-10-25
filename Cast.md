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
- unmaintained

### [dart_chromecast](https://pub.dev/packages/dart_chromecast)

- Google Cast
- unmaintained

### [flutter_cast_video](https://pub.dev/packages/flutter_cast_video)

- Google Cast
- unmaintained

## Service Discovery

### [bonsoir](https://pub.dev/packages/bonsoir)

- network discovery/broadcast
- active

### [discomposed](https://pub.dev/packages/discomposed)

- service discovery via SSDP, MDS, NSD, UPNP, N-UPNP
- active, but private repo

### [multicast_dns](https://pub.dev/packages/multicast_dns)

- service discovery over multicast DNS (mDNS), Bonjour, and Avahi
- active, from flutter.dev
