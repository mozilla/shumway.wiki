# Shumway - AVM2

## Overview

Shumway AVM2 is a pure JavaScript implementation of the [ActionScript Virtual Machine 2](http://www.adobe.com/content/dam/Adobe/en/devnet/actionscript/articles/avm2overview.pdf) (AVM2) which is responsible for executing ActionScript 3 (AS3) bytecode. ActionScript 1 & 2 are executed by AVM1 and are not described here.

[ActionScript3](http://en.wikipedia.org/wiki/ActionScript) is a dialect of ECMAScript and thus a superset of JavaScript. One would thus hope that a straight forward translation from AS3 to JS would be possible, unfortunately this is not always the case. The design philosophy of Shumway AVM2 is to map the JavaScript-like features of AS3 directly to JavaScript and then try to emulate the rest.

## ABC File Format

Unlike JavaScript, AS3 code is not delivered in source form, instead it is packaged in a compact stack-based bytecode format called ABC (ActionScript Byte Code). 