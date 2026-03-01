# Subnet Canvas — [subnetcanvas.com](https://subnetcanvas.com)

A visual IPv4 subnet design tool. Split and join subnets, add notes and colour, then share your design with a single URL.

## Design Tenets

The following tenets drive all design decisions. New features and pull requests should align to these, or propose a revision.

- **Simplicity is king.** Network admins are busy — Subnet Canvas should always be easy for first-time users to quickly and intuitively use.
- **Subnetting is design work.** Promote features that enhance visual clarity and easy mental processing of even the most complex architectures.
- **Users control the data.** We store nothing, but provide convenient ways for users to save and share their designs.
- **Embrace community contributions.** Consider and respond to all feedback and pull requests in the context of these tenets.

## Cloud Subnet Modes

### Standard

- Smallest subnet: /32
- Two reserved addresses per subnet of size ≤ 30:
  - Network Address (network + 0)
  - Broadcast Address (last network address)

### AWS ([docs](https://docs.aws.amazon.com/vpc/latest/userguide/subnet-sizing.html))

- Smallest subnet: /28
- Five reserved addresses per subnet:
  - Network Address (network + 0)
  - AWS Reserved — VPC Router
  - AWS Reserved — VPC DNS
  - AWS Reserved — Future Use
  - Broadcast Address (last network address)

### Azure ([docs](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-faq#are-there-any-restrictions-on-using-ip-addresses-within-these-subnets))

- Smallest subnet: /29
- Five reserved addresses per subnet:
  - Network Address (network + 0)
  - Azure Reserved — Default Gateway
  - Azure Reserved — DNS Mapping
  - Azure Reserved — DNS Mapping
  - Broadcast Address (last network address)

### OCI ([docs](https://docs.oracle.com/en-us/iaas/Content/Network/Concepts/overview.htm#Reserved__reserved_subnet))

- Smallest subnet: /30
- Three reserved addresses per subnet:
  - Network Address (network + 0)
  - OCI Reserved — Default Gateway Address (network + 1)
  - Broadcast Address (last network address)

## Getting Started

See the [Development Guide](docs/DEVELOPMENT.md) for local setup instructions.

```shell
git clone https://github.com/abunnyuk/visualsubnetcalc.git
cd visualsubnetcalc
nvm use
cd src && npm install && npm run build && npm start
```

> A [Dev Container](.devcontainer/devcontainer.json) is provided for a zero-config environment in VS Code or GitHub Codespaces.

### Running in a Container

```bash
docker run -d -p 8080:8080 --name subnetcanvas subnetcanvas:latest
```

See the [Deployment Guide](docs/DEPLOYMENT.md) for full details.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## Credits

Subnet Canvas is built on [visualsubnetcalc](https://github.com/ckabalan/visualsubnetcalc) by [Caesar Kabalan](https://www.caesarkabalan.com/) and [contributors](https://github.com/ckabalan/visualsubnetcalc/graphs/contributors), itself inspired by the [original tool](https://www.davidc.net/sites/default/subnets/subnets.html) by [davidc](https://www.davidc.net/).

Split icon by [Freepik](https://www.flaticon.com/authors/freepik) from [Flaticon](https://www.flaticon.com/).

## Licence

Released under the [MIT Licence](LICENSE).
