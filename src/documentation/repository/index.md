---
layout: page
title: Repository overview
page_id: repository-overview
redirects:
  - /docs/overview_repositories/
---

Check out the {% id_link doc-nav %} if you want to have a tree like structure of the documentation or the {% id_link system-overview %} to have an overview of the eco-system.

## Python

 |Category| GitHub repository | Documentation | Explanation |
|---| -----------------  |--------------| ----------------|
|![pc with crazyflie radio PA](/images/documentation/overview/pc.png){:width="50px"}| [crazyflie-clients-python](https://github.com/bitcraze/crazyflie-clients-python) | [Docs]({% repo_doc_url crazyflie-clients-python %}) | This GitHub repository contains the source code for the python-based client for on the PC. This repository relies on the [crazyflie-lib-python](https://github.com/bitcraze/crazyflie-lib-python). The documentation also includes several user guides. |
|![pc with crazyflie radio PA](/images/documentation/overview/pc.png){:width="50px"}|  [crazyflie-lib-python](https://github.com/bitcraze/crazyflie-lib-python) | [Docs]({% repo_doc_url crazyflie-lib-python %}) | This GitHub repository contains the source code for the python library client to control the Crazyflie<sup>®</sup> from the PC. The documentation also includes the instructions to handle the USB access rights for the {% id_link product-crazyradio-2-0 %}|
|![pc with crazyflie radio PA](/images/documentation/overview/pc.png){:width="50px"}|  [crazyflie-demos](https://github.com/bitcraze/crazyflie-demos) |  | This GitHub repository hosts a collection of self-contained demos for the Crazyflie<sup>®</sup> platform in several languages. The Python scripts run on the PC and use the [crazyflie-lib-python](https://github.com/bitcraze/crazyflie-lib-python).|
|![pc with crazyflie radio PA](/images/documentation/overview/pc.png){:width="50px"}|  [crazyflie-testing](https://github.com/bitcraze/crazyflie-testing) | [Docs]({% repo_doc_url crazyflie-testing %}) | This GitHub repository contains the infrastructure for defining tests and test sites for Bitcraze devices. |
|![Loco Positioning System](/images/documentation/overview/lpssystem.png){:width="100px"}|[lps-tools](https://github.com/bitcraze/lps-tools ) | | This GitHub repository contains the source code for the the loco positioning Node configuration tool.|


## C-based Firmware

|Category| GitHub repository | Documentation | Explanation |
|----| -----------------  |--------------| ----------------|
|![crazyflie](/images/documentation/overview/crazyflie.png){:width="100px"}| [crazyflie-firmware](https://github.com/bitcraze/crazyflie-firmware) | [Docs]({% repo_doc_url crazyflie-firmware %}) | The firmware that handles the main autopilot on the STM32F4. The documentation also explains about the CTRP protocol between the PC and mobile clients and the Crazyflie. |
|![crazyflie](/images/documentation/overview/crazyflie.png){:width="100px"}| [crazyflie2-nrf-firmware](https://github.com/bitcraze/crazyflie2-nrf-firmware)| [Docs]({% repo_doc_url crazyflie2-nrf-firmware %}) |  The firmware that runs on the NRF51, which handles the radio and power management. The documentation also explains about the ST link protocol for communication between the STM32 and the NRF51. |
|![Crazyradio](/images/documentation/overview/crazyradiopa.png){:width="50px"}|  [crazyradio-firmware](https://github.com/bitcraze/crazyradio-firmware) | [Docs]({% repo_doc_url crazyradio-firmware %}) | This GitHub repository contains the source code for the firmware of the {% id_link product-crazyradio-pa %}.|
|![Crazyradio 2.0](/images/documentation/overview/crazyradiopa.png){:width="50px"}|  [crazyradio-2-0-firmware](https://github.com/bitcraze/crazyradio2-firmware) | [Docs]({% repo_doc_url crazyradio2-firmware %}) | This GitHub repository contains the source code for the firmware of the {% poplink crazyradio-2-0 %}.|
![Loco Positioning System](/images/documentation/overview/lpssystem.png){:width="100px"}| [lps-node-firmware](https://github.com/bitcraze/lps-node-firmware) | [Docs]({% repo_doc_url lps-node-firmware %}) | This GitHub repository contains the source code for the {% id_link product-loco-pos-node %}. The documentation also includes several user guides how to set the system up and also explains the interaction with the {% poplink loco-positioning-deck %} of the Crazyflie. |
|![crazyflie](/images/documentation/overview/crazyflie.png){:width="100px"}| [crazyflie-demos](https://github.com/bitcraze/crazyflie-demos)|  |  This GitHub repository hosts a collection of self-contained demos for the Crazyflie<sup>®</sup> platform in several languages. The firmware demos are written in C as apps that run onboard the Crazyflie, built on top of the [crazyflie-firmware](https://github.com/bitcraze/crazyflie-firmware).|
||[aideck-gap8-examples](https://github.com/bitcraze/aideck-gap8-examples ) | [Docs]({% repo_doc_url aideck-gap8-examples %}) | This repository contains examples for the {% id_link product-ai-deck-1-1 %}. |
||[aideck-esp-firmware-v2](https://github.com/bitcraze/aideck-esp-firmware-v2) | [Docs]({% repo_doc_url aideck-esp-firmware-v2 %}) | This repository contains the NanoCockpit firmware for the ESP32 on the {% id_link product-ai-deck-1-1 %}. |
||[aideck-esp-firmware](https://github.com/bitcraze/aideck-esp-firmware) | | This repository contains the original firmware for the ESP32 on the {% id_link product-ai-deck-1-1 %}, which the examples that do not use NanoCockpit need. |

## Other languages

|Category| GitHub repository | Documentation | Explanation |
|---| -----------------  |--------------| ----------------|
|![Mobile Devices](/images/documentation/overview/phone.png){:width="50px"}| [crazyflie-android-client](https://github.com/bitcraze/crazyflie-android-client) | [Docs]({% repo_doc_url crazyflie-android-client %})| The repository contains the source code of the [Android client app](https://play.google.com/store/apps/details?id=se.bitcraze.crazyfliecontrol2). The documentation also include instructions on how to use it.|
|![Mobile Devices](/images/documentation/overview/phone.png){:width="50px"}| [crazyflie-ios-client](https://github.com/bitcraze/crazyflie2-ios-client) | [Docs]({% repo_doc_url crazyflie2-ios-client %})| The repository contains the source code of the [IOS client app](https://apps.apple.com/us/app/crazyflie-2-0/id946151480). The documentation also include instructions on how to use it.|
|![lighthouse system](/images/documentation/overview/lighthouse.png){:width="100px"}|[lighthouse-fpga](https://github.com/bitcraze/lighthouse-fpga ) |  | This repository contains the FPGA source code for calculating position with the {% poplink lighthouse-deck %}. |

## Bootloaders

 |Category| GitHub repository | Documentation | Explanation |
|---| -----------------  |--------------| ----------------|
|![crazyflie](/images/documentation/overview/crazyflie.png){:width="100px"}| [crazyflie2-stm-bootloader](https://github.com/bitcraze/crazyflie2-stm-bootloader)| |  The bootloader of the STM32. |
|![crazyflie](/images/documentation/overview/crazyflie.png){:width="100px"}| [crazyflie2-nrf-bootloader](https://github.com/bitcraze/crazyflie2-nrf-bootloader)|  |  The bootloader of the NRF51. |
|![Loco Positioning System](/images/documentation/overview/lpssystem.png){:width="100px"}| [lps-node-bootloader](https://github.com/bitcraze/lps-node-bootloader) |  | This repository contains the source code for the bootloader of the {% id_link product-loco-pos-node %}. |
|![lighthouse system](/images/documentation/overview/lighthouse.png){:width="100px"}| [lighthouse-bootloader](https://github.com/bitcraze/lighthouse-bootloader ) | [Docs]({% repo_doc_url lighthouse-bootloader %}) | This repository contains the source code for the bootloader of the {% poplink lighthouse-deck %}. |
| | [aideck-gap8-bootloader](https://github.com/bitcraze/aideck-gap8-bootloader)|  |  The AI deck GAP8 bootloader |
|![Crazyradio 2.0](/images/documentation/overview/crazyradiopa.png){:width="50px"} | [crazyradio2-bootloader](https://github.com/bitcraze/crazyradio2-bootloader)|  |  The Crazyradio 2.0 bootloader |

## Tooling

|Category| GitHub repository | Documentation | Explanation |
|----| -----------------  |--------------| ----------------|
|![toolbelt](/images/documentation/overview/docker.png){:width="50px"}| [Toolbelt](https://github.com/bitcraze/toolbelt) | [Docs]({% repo_doc_url toolbelt %}) | The toolbelt is a utility to run tools for testing and building of software modules.|
|![crazyflie](/images/documentation/repository/vm_logo.png){:width="50px"}| [Virtual Machine](https://github.com/bitcraze/bitcraze-vm) | | The virtual machine is a preprepared development environment.|
|![crazyflie simulation](/images/documentation/overview/crazyflie.png){:width="100px"}| [crazyflie-simulation](https://github.com/bitcraze/crazyflie-simulation) | [Docs]({% repo_doc_url crazyflie-simulation %}) | This repository contains several simulation examples and models that the users can use before flying on the real platform |
