# Docker Apps

Docker lets you run small, ready-made applications on the NAS — things like a photo gallery, a media server, or a download manager — without installing anything by hand. Each application runs in its own self-contained **container**, separate from the rest of the system.

The **Docker** icon on the [desktop](The-Desktop) only appears once Docker is installed and running. Its window has a menu down the left side with four sections — **Containers**, **Images**, **Stacks** and **Volumes and networks** — and the section you pick is shown on the right. If the window is made narrow, the menu shrinks to icons only.

## Docker status and the service

The **Docker** page of the window shows whether Docker is running and which version it is. From there you can:

- **Restart the service** — useful if Docker misbehaves. Running containers restart with it if they are set to do so.
- **Stop the service** — asks you to confirm first, because every running container stops with it and the other Docker sections stay unavailable until you start it again.
- **Start the service** — shown instead of the two buttons above when Docker is installed but not running.

## Key ideas, kept simple

- **Images** are the installable "packages" for applications — think of an image as the installer for a container.
- **Containers** are running (or stopped) copies of an image — the actual applications.
- **Stacks** are groups of containers that are meant to run together as one application.
- **Volumes and networks** are how containers store files persistently and talk to each other and to the network; you'll rarely need to touch these directly unless an application's instructions ask you to.

## Looking at a container

Each container is a row you can **expand**. The collapsed row shows its name, image, state, processor and memory use. Expanded, it also shows:

- the **ports** it publishes to the NAS (if it publishes none, the page tells you to reach it by its IP address);
- for each **network** it is connected to: the network name, its **IP address**, the gateway and the MAC address (and the IPv6 address if it has one). A stopped container has no address yet and shows `--`;
- the buttons to **Stop**, **Restart**, open a **[Terminal](#terminal-of-a-container)**, **Edit**, see the **Logs** or **Delete** it.

## Terminal of a container

**Terminal** opens a command line inside a **running** container. It opens in the Docker window, with a button to go back to the containers; **Open the terminal in a new window** opens it in a separate window instead. Both are greyed out while the container does not run.

- The command line is `bash` if the container has it, otherwise `sh`. Some images contain no command line at all: the terminal then cannot be used with them.
- You are signed in as the account the image runs as. This is often the administrator (**root**), but not always.
- Closing the terminal ends the command line and the commands running in it. A command started with `nohup` keeps running.
- Opening and closing a terminal are recorded in the [audit log](Alerts-and-Activity).
- Anything you change inside the container, outside its storage locations, is lost when the container is recreated, for example by an update.

## Creating or editing a container

The container dialog is split into collapsible sections; only one is open at a time:

1. **Settings** — the image, the name, the network and the restart policy.
2. **Ports** — which port of the NAS leads to which port of the container.
3. **Environment variables**
4. **Storage locations** — NAS folders or Docker volumes mapped inside the container. Type the path of the folder (for example `/srv/nas/photos`) or the name of a Docker volume, or click the folder icon to choose a folder (right-click a folder in that window to create a new one inside it). A path must exist on the NAS; you can also type the path of a single file.
5. **Capabilities** — the Linux rights granted to the container.

## Creating or editing a stack

The stack dialog has two tabs:

- **Compose file** — the `compose.yml` of the stack. It is checked as you type; a file with an error can't be saved. The **Insert a NAS folder path** button adds a NAS folder where the cursor is.
- **Environment file** — the optional `.env` file of the stack, saved next to `compose.yml`. Write one `NAME=value` per line (lines starting with `#` are comments), then use the values in the compose file as variables, for example `${PORT}`. It is the right place for passwords. The compose file is checked together with it, so a variable defined only here is accepted. Leave it empty if you don't need one: an empty file is not kept.

Both files are saved together by **Save** or **Save and start**.

### Network settings of a stack (address, gateway, DNS)

UrsaNAS has no form for the IP address of a Docker container: you set it in the compose file of a stack. Docker does the rest. Two recipes cover most needs.

**A fixed address on a private network.** The container keeps the same address inside a network of its own, and you reach it through the ports you publish. Choose a subnet that no other network of the NAS or of your home uses (the **Networks** tab lists the existing ones); Docker refuses a subnet that overlaps another.

```yaml
services:
  web:
    image: nginx:1.27
    ports:
      - "8081:80"                      # not 8080: UrsaNAS itself uses it
    networks:
      appnet:
        ipv4_address: 172.28.0.10      # inside the subnet below
    dns:
      - 192.168.1.1                    # name servers of the container
    dns_search:
      - home.lan                       # completes short names

networks:
  appnet:
    ipam:
      config:
        - subnet: 172.28.0.0/24
          gateway: 172.28.0.1          # the NAS's side of this network
```

**An address on your real network.** With a `macvlan` network, the container appears on your home network as a separate machine, with an address, a gateway and DNS servers of that network. No port needs to be published.

```yaml
services:
  web:
    image: nginx:1.27
    hostname: web
    mac_address: "02:42:c0:a8:01:32"   # optional: a fixed hardware address
    networks:
      lan:
        ipv4_address: 192.168.1.50
    dns:
      - 192.168.1.1
    dns_search:
      - home.lan

networks:
  lan:
    driver: macvlan
    driver_opts:
      parent: eth0                     # the NAS interface, as the Network page names it
    ipam:
      config:
        - subnet: 192.168.1.0/24       # your real network
          gateway: 192.168.1.1         # your router
          ip_range: 192.168.1.192/28   # optional: where Docker picks addresses itself
```

Keep in mind:

- The **address** must belong to the **subnet**, and the **gateway** is an address of the same network. For a real network, the subnet and the gateway are those of your router, and the address must be one that no other device uses and that your router's DHCP does not hand out.
- `parent` is the name of an interface shown in [Network](Network): a network card, or a bridge if the NAS has one. A Wi-Fi interface usually does not work with macvlan.
- Docker allows **one macvlan network per interface**: a second one on the same `parent` is refused ("already using parent interface"). Put all the containers of that interface on the same network, created in the **Networks** tab and shared as shown below, or use another interface.
- As the **Networks** tab explains, the NAS itself cannot reach a macvlan container through the interface it is attached to: use another computer.
- `dns` replaces the name servers the container would get from the NAS. `dns_search` is the domain added to short names, as in the Search domain of an [LXC container](LXC-Containers#changing-a-containers-settings).
- To share one network between several stacks, create it first in the **Networks** tab, then use it in each stack with `external: true`:

  ```yaml
  networks:
    lan:
      external: true
  ```

  Here `lan` must be the exact name of the network in the **Networks** tab.
- A change of address is applied when the stack's containers are recreated: use **Save and start**, or **Rebuild**. Anything written inside a container itself is lost then, as for any [update](#updating-applications).

## Updating applications

UrsaNAS can tell you when a newer version of an image has been published. It never updates anything by itself: you decide when.

**Check for image updates**, at the top of the **Images** section, asks the registries (Docker Hub, for example) about the images your containers use. Nothing is downloaded. The date of the last check is shown next to the button. The result is shown as a label in the **Images**, **Containers** and **Stacks** sections. If you turn on the scheduled update check in the system settings (it is off by default), the images are checked at the same time and the result is written to the activity log.

| Label | Meaning |
|---|---|
| **Up to date** | The NAS has the version the registry currently publishes. |
| **Update available** | A newer version was published under the same name. |
| **To recreate** | The new image is already on the NAS, but the container still uses the old one. |
| **Pinned version** | The image is fixed to one exact version (`@sha256:…`), so there is nothing to update. |
| **Cannot be checked** | The image was built on the NAS, is in a private registry, or the registry could not be reached. Hover over the label, or expand the container, to see why. |

In the **Stacks** section, **Rebuild** recreates **all** the containers of the stack with the images already on the NAS, then starts them. It doesn't look for newer versions (an image that is missing from the NAS is still downloaded, and so is one your compose file asks to always pull). It asks you to confirm: volumes and NAS folders are kept, but anything written inside a container itself is lost.

Image updates are applied from the **Images** section. Press **Update** on the image (shown only when there is something to apply). The confirmation names what is affected:

- **Single containers** that use the image: UrsaNAS downloads it and recreates each container with the same settings. If the new container can't be created, the previous one is put back; this does not cover an application that starts and then fails. A container with settings UrsaNAS can't reproduce is not updated, and you are told why.
- **Stacks** that use the image: the whole stack is updated. Its other images are downloaded too, so other services can be recreated, and a stopped stack is started.

Volumes and NAS folders are kept, but **anything written inside a container itself is lost**. If one item fails, the others are still updated, and you see the result.

The image that was replaced is then deleted. It is kept if it still has another name or if a container still uses it. Only the image you updated is cleaned up this way: when a stack update also replaces other images, or for older leftovers (shown without a version), use **Clean unused images**. To go back to a deleted version you have to download it again by its exact version number.

For an image that **cannot be checked** (a private registry, for example), use **Download an image** with the same name: if a new version arrives, the image shows **To recreate** and gets the **Update** button.

Keep in mind:

- Only the name you use is followed. With `nginx:1.27`, a new publication of `1.27` is reported, but the release of `1.28` is not.
- Private registries can't be checked: the credentials of `docker login` are not used.
- For images published for several processor types, a change that concerns another type can be reported too.

## Volumes and networks

This section has two tabs, **Volumes** and **Networks**.

## Networks

In the **Networks** tab, the list works the same way: click a network to expand it and see its subnet, gateway, IP range, IPv6, the containers connected to it, and a **Delete network** button. The networks Docker creates itself (`bridge`, `host`, `none`) cannot be deleted.

**Create a network** asks for:

- a **name**;
- a **driver**:
  - **Bridge** — a private network inside the NAS. Containers get their addresses from it, and you publish ports to reach them. This is what you want most of the time.
  - **Macvlan** — gives each container its own address on your real network, as if it were a separate machine. You choose the **network interface** of the NAS to attach it to and a **mode** (Bridge, Private, VEPA or Passthru).
  - **IPvlan** — like Macvlan, but containers share the NAS's hardware address. You choose the interface and a mode (L2 or L3).
- a **subnet** (for example `172.20.0.0/16`), a **gateway** and an **IP range**, all optional for Bridge. Macvlan and IPvlan need a subnet that matches your real network.
- whether to **enable IPv6**.

> **Good to know:** with Macvlan and IPvlan, the NAS itself cannot reach its own containers through the interface they are attached to — this is how Linux works, not a fault. Reach them from another computer on the network instead.

## A folder a container uses

If a container needs access to your files (for example, a media server reading your video folder), point it at the folder when you set it up. Keep in mind: a container that reads a NAS folder has **full access** to it, regardless of the [permissions](Advanced-Permissions) you've set up for people connecting to that share — permissions only apply to network connections, not to containers running on the NAS itself.
