# Overview

One of the goals of the Shumway project is to provide a secure solution that will make execution of wide variety of SWF files possible. The Shumway SWF player (at least its major parts) has to operate in the JavaScript/HTML5 sandbox therefore reducing attack surface -- any security defect in the JavaScript/HTML5 sandbox will not be only Shumway project's issue but a browser's one. Also, in most of the cases, crashes associated with using HTML5 APIs can often be reproduced by a regular web page.

In its current state, HTML5 cannot provide all variety of the APIs that Flash implementeds: some of the APIs might have different security model (e.g. CORS vs crossdomain.xml), or just be unsafe or proprietary (e.g. DRM). That being said, in some cases we will need to poke some holes to extend the functionality of the HTML5.

_NOTE:_ The Shumway project is quickly evolving so this document can be out-of-date. Please also consult the source code in the primary repository.

## Shumway SWF Player Components

Typical deployment of the Shumway is split into two major components: gfx and player. The gfx component is responsible to display graphics and to handle user events. The player component contains ActionScript virtual machines and SWF timeline interpreter.

The player component loads a SWF binary file, parses and interprets/compiles/executes script code provided in this file. We are trying really hard to forbid access to the global JavaScript object, however at the moment it is not a trivial task to proof that, therefore we will declare this component unsafe and will be trying to protect external system (a browser, a web page, the gfx component, etc.) by using outer sandboxes. Also the player component handles data that is requested/originated from some domains (will be discussed below) and can be exposed to other systems, e.g. a web page or gfx component.

The gfx component is responsible only to parse and display the data provided by the player component and to relay events (mouse/keyboard/display) to the player component. No external script execution is performed. The gfx component only handles data provided by the player component and provided via user interface. So let's declare this component safe.

JavaScript prefers asynchronous method of communication between systems. The gfx and player components use this type of communication in most of the case. However in some cases the player component has to send synchronous requests to the gfx component.

# Deployment in the Firefox Extension

## Single Process Deployment

<img src="https://docs.google.com/drawings/d/1N4zNnAQfbb2mnT3McWom0PVZGWR9L8PlLoFOP_IWGxE/pub?w=939&amp;h=715">

## Multi-process Deployment

<img src="https://docs.google.com/drawings/d/10hFFb9LKhY_d654eih2BNwXfG6MgrmXmS8bWMJ6EGhk/pub?w=1106&amp;h=701">


# Deployment on the Web

As a by-product, we are trying to maintain the Shumway SWF player as a web application. It has functionality that is limited by a natural HTML5 sandbox, e.g. loading files is limited to CORS policies and extended functionality (such as setClipboard) is not available.

<img src="https://docs.google.com/drawings/d/1i2vTrtBp2ULPz-0VzdblYmo0MUtU0PBhZqldiWgT5yA/pub?w=762&amp;h=428">

The gfx and player components located on the same domain allowing player perform sync requests/calls to gfx components.

# Flash Security Model References

The following material can be useful:

1. [Cross-domain policy file specification](http://www.adobe.com/devnet/articles/crossdomain_policy_file_spec.html)
1. [https://helpx.adobe.com/flash/kb/control-access-scripts-host-web.html](https://helpx.adobe.com/flash/kb/control-access-scripts-host-web.html)
1. [flash.system.Security.allowDomain](http://help.adobe.com/en_US/FlashPlatform/reference/actionscript/3/flash/system/Security.html#allowDomain%28%29)
1.