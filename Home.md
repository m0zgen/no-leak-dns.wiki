Welcome to the `no-leak-dns` wiki! In this repo we are trying to collect Public DoH/DoT DNS services which has or not 3rd party DNS upstreams.

## Columns

* Name - Service name with URL
* DNS Services - Connections data
* IPv6 - Yes/No
* Logs - Yes/No
* 3rd - 3rd party DNS Yes/No
* Comments - Additional comments

# Example

| Name | DNS Services | IPv6 | Logs | 3rd | Comments |
|------|--------------|------|------|-----|----------|
| [AdGuard DNS](https://adguard.com/en/adguard-dns/overview.html) | DoH: `https://dns.adguard-dns.com/dns-query`<br>DoT: `dns.adguard-dns.com` | ✅ | ❓ | ❌ | Ad-blocking with:<br>•  DNSSEC, TLS 1.3, DoT & DoQ |
| [BlahDNS](https://blahdns.com/) | DoH DE: `https://doh-de.blahdns.com/dns-query`<br>DoT DE: `dot-de.blahdns.com` | ✅ | ❌ | ❌ | A hobby Adblock DNS project |
| [CleanBrowsing](https://cleanbrowsing.org/) | DoH: `https://doh.cleanbrowsing.org/doh/security-filter/`<br>DoT: `security-filter-dns.cleanbrowsing.org` | ✅ | ❌ | ❌ | Family Filter, Adult Filter, Security Filter |
| [Cloudflare](https://1.1.1.1/) | DoH: `https://dns.cloudflare.com/dns-query`<br>DoT: `one.one.one.one` | ✅ | ❓ | ❌ | DNSSEC, TLS 1.3, DoT & DoH |
| [DNS.SB](https://dns.sb/) | DoH: `https://doh.dns.sb/dns-query`<br>DoT: `dot.sb` | ✅ | ❓ | ❌ | DNSSEC, TLS 1.3, DoT & DoH |
| [OpenBLD.net](https://openbld.net/) | DoH: `https://doh.openbld.net/dns-query`<br>DoT: `dot.openbld.net` | ✅ | ❌ | ❌ | •  HTTP/2, TLSv1.2, TLSv1.3, GeoDNS<br>•  [How it works](https://openbld.net/docs/overwiew/how-it-works/)|
| [OpenDNS](https://www.opendns.com/setupguide/) | DoH: `https://doh.opendns.com/dns-query`<br>DoT: `dns.opendns.com` | ✅ | ❓ | ❌ | DNS from Cisco |

## Contribute

* Edit page
* Save changes
* Create PR 

After checks newest added service, PR will be reviewed.

## License

* [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/deed.en)

