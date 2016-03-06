# Whos (The Guiding Light) #
Target audience remains the core audience at the tip of the spear regarding Blender development. Small studios, independent artists, and intermediate to advanced imagers focused on moving images.

# Whats (The Commandments) #
 1. **Offline / Always a Proxy, but Close** Thou shalt be an offline editor in all ways, not worrying about final production online quality.
 1. **Plays Well With Others / Don't Attempt Nor Worry About Doing Everything** Thou shalt support an interchange / interoperability with thy neighbor. Thou shalt not misconstrue this rule to mean that all neighbors are equal, but rather consider industrial imaging neighbors only, such as Resolve, Nuke, Baselight, Lustre, Hiero, and such.
 1. **Blender Design Patterns / Not Reinventing the Wheel** Thou shalt leverage existing Blender workflow principles and design patterns.
 1. **Realtime Performance / Many Shots, No Waiting** Thou shalt move swiftly and implement design patterns that support said realtime in spite of Blinn's Law.
 1. **Precision Accuracy / A Slipped Frame is a Failed Project** Thou shalt never slip a frame or slide an audio track.
 1. **BINAC** **B**lender **I**s **N**ot **A**n **E**ncoder. Thou shall not worry about Quake 2 codecs, Second Life video formats, despite the Linden Dollars offered. Thou shall remember **Commandment Two**.
 1. **Blocking and Beats / Good Enough is Good Enough** Thou shalt focus on beats and blocking with **Commandment Five**. Thou shalt not lay nor mingle with pixel intercourse.
 1. **Strips as View / Interact and Serve Other Views**. Thou shall not be firewalled and share metadata.
 1. **Still Image Formats / The Still Image is a First Class Citizen** Thou shall not frown upon the single archival frame.

# Hows #

 1. **Offline / Always a Proxy, but Close**
  1. Half float. In order to support as-close-as-possible to online results, half float is required for proper linearization and offline manipulations.
  1. Variables, curves, and numerical values should strive to be 1:1 with their online counterparts, such as those values found in the compositor, or ASC CDL values.
 1. **Plays Well With Others / Don't Attempt Nor Worry About Doing Everything**
  1. Support some forms of existing EDLs for interchange. Baseline reference for interchange support should be interactions with Hiero and Resolve.
  1. Support / Carve out a Libre / Open Source variant of an EDL format. In the case of a focused Blender variant, aspire to keep it well documented for other projects to uptake.
