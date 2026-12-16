---
layout: post
title:  "Setting up Immich on a Synology NAS"
date:   2026-12-09 13:00:00 -0800
categories: personal computer
teaser: personal/immich.png
excerpt: "Getting Immich photo software working on my Synology NAS, accessible remotely."
---


{% assign img = "/assets/img/personal/synology-immich/" %}

Turns out it's still a real slog to search for how-to guides when trying to set up a system with multiple moving pieces.  I set up [rsync on my Synology in the last episode]({% post_url 2026-01-23-synology-rsync %}), and now I'll reveal the steps that helped me get Immich set up on my NAS.

Here's the canonical use case.  You're sick of Google Photos, iCloud, and/or OneDrive.  You get frustrated about the disjointed functionality (all have shortcomings), whether your photos are being used for training, want some control over your photos, and overbearing worry that if you stop paying for the cloud provider, all your photos will just go poof.

There are several self-hosting photo applications out there.  I won't try to belabor why to pick one over the other, but there are several reasons I landed on [Immich](https://immich.app).  

* **Supports 'external libraries'**: A lot of the other photo applications require adding photo libraries through their typical photo ingestion process. Immich supports [adding external libraries](https://docs.immich.app/features/libraries) through a _read-only mount_, merging those photos into the same library view as photos uploaded through mobile devices, and adds metadata only in its own database.  Therefore, I can maintain our existing photo library collection (e.g., those photos taken by our DSLR/point-and-shoots) whose origin is on a desktop computer, and sync that to the NAS to a well-known spot that Immich can pick it up.
* **Supports people tagging, semantic search**: Immich has great [facial recognition](https://docs.immich.app/features/facial-recognition) and [semantic search](https://docs.immich.app/features/searching), and all work locally without needing to use a cloud service.  For example, searching for "bus" finds pictures that show buses, the _inside of buses_(!), and drawings and cakes of buses.
* **Supports multiple uploaders**: Immich has a feature called [partner sharing](https://docs.immich.app/features/partner-sharing), where multiple users of an Immich instance can share photos with each other.  Multiple people can log into a single Immich instance and choose what photos to share.  
* **Supports automatic transcoding/thumbnails**: While thumbnails are natural feature of many photo apps (making it much quicker to browse sets of photos), automatic transcoding is not.  This means that you can't naturally view video "thumbnails" on the go.  In fact, this was the main thrust that moved us away from the natural [Synology Photos app](https://kb.synology.com/en-us/DSM/tutorial/Quick_Start_Synology_Photos) ([you have to install an extension](https://kb.synology.com/en-us/DSM/tutorial/Unable_to_view_HEIC_photos_HEVC_videos_on_Synology_Photos)!?).
* **Supports backing up photos nightly while charging**: You can [set up the Immich mobile app to backup photos](https://docs.immich.app/features/mobile-backup) after it's been stably charging for 10 minutes!

Immich is both server-side software and Android/Apple apps.  Once the server is set up, the app is pointed to the server and the user logs in.  [The interface looks much like Google Photos](https://demo.immich.app/).

![Showing an example of the photoroll]({{ "demo.png" | prepend: img }}){:class="img-fluid"}

If that all seems good to you, read on!

## Ingredients
I got a Synology DS923+ (the [modern version is the DS925+](https://www.synology.com/en-us/products/DS925+)) a couple years ago.  To go with it, I also got four Seagate 8TB IronWolf 7200rpm NAS drives.  In RAID 5 (or Synology's SHR1), this means about 20TB usable space.  

Since the Synology only ships with 4GB RAM, it's also recommended to upgrade it---especially if you're doing a bunch of Docker containers and services and whatnot.  I ended up getting a set Crucial 32GB DDR4 2666 MHz SO-DIMM (2x16).  I used [this Reddit thread](https://www.reddit.com/r/synology/comments/zmjh45/third_party_ram_options_for_ds923/) and [this guide](https://nascompares.com/ram/synology-ds923-compatible-ram-upgrade/) for installing the RAM (pull out all the drives, RAM lives on the right wall).

It's not necessary to have a M2 SSD, but it can help [with read caching](https://kb.synology.com/en-us/DSM/help/DSM/StorageManager/genericssdcache?version=7).  In my experience, it does speed things up, but with the price of hard drives it's probably not worth it!

## Prerequisites
You should have some photos to upload!  For the purposes of this article, I have a mobile phone with some photos, and a folder already on my NAS with some already-organized photos in folders by year, then album.

What we're going to set up is:
* Immich, running as a server application on an always-on NAS,
* Immich mobile app, running on the phone and backing up at night while charging,
* Tailscale, allowing access for the mobile app to contact the server application running behind your router, and 
* DNS forwarding rules on your router, letting you use a consistent URL to connect to your Immich server whether you are in your own Wi-Fi or out in the big wide world.

## Getting familiar with Synology

## Setting up Immich

## Setting up Tailscale

## Setting up local _and_ remote connectivity

## Using Immich

## Staying up to date: Immich and Tailscale
