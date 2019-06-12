# What is This Document? #
This document is a distillation of having participated in motion picture imaging for an extended period as well as having watched countless Libre / Open Source editors attempt the massive task. It is with this unique vantage that the following design tenets are proposed as guidelines for design of Blender's VSE redesign.

To avoid confusion in terminology, this document uses the terms **offline** and **online**. They are used in the historical context of editorial, where **offline** represents a reduced quality version and **online** represents the highest possible quality. This is somewhat an inversion of *rendering* terms, where online rendering represents the real time version, and offline the non-real time. In terms of Blender, this is similar to the more newly established realtime viewport renderer of Eevee vs the not realtime but higher and proper quality engine of Cycles; it's important that they behave as close as possible to each other.

# What Might a Pipeline Look Like Using this Outline? #

 1. **Animatic / Previsualization**
  - The reimagined strip view would fulfill the same role as the VSE here, syncing up various thumbnailed sketches or proxied slugs for assembling a completed pre-production vision.
 2. **Editorial**
  - Assuming footage has been rendered or shot, editorial takes the work up to final cut / picture lock.
  - All archival footage assets are substituted for offline quality versions.
  - Offline colour adjustments / blending should match relatively closely to the final online renderings, but still reduced quality for realtime playback, yet useful in terms of numerical values for interchanging into other contexts or applications.
 3. **Assembling of Complex Shots**
  - Where shots require several elements to complete, the strip view would help assemble them in a *conforming* fashion, ready for commencement of final work in the compositor or another tool.
 4. **Grading**
  - Per-shot complex grades are accomplished in conjunction with the strip view, where an additional per-shot nodal grading chain could be constructed based on the shot metadata such as frames etc.
  - Virtually identical to the existing pattern of materials in the nodal compositor for use with Cycles; one material per node view, one shot per node view.
 5. **Conforming**
  - The act of bundling up all finished frames into a final work, including pixel perfect, highest possible quality blending, dissolving, and such between shots.

# Whos (The Guiding Light) #
Part of the issue previously plaguing the VSE is a diversity of audiences pulling in a million diverse contexts. The designed audience is assumed to be the Blender Studio with respect to the open movies. The benefits of choosing such an audience is:
1. Clear examples production problems that occurred historically, along with the solutions.
2. First hand knowledge and experience that eclipses many entry level hobby demands.
3. A specific design paradigm in that the work must fit within the contexts of the type of content Blender was designed to generate.

The benefits of focusing on the above audience extends to small studios and intermediate to advanced motion picture creators, of course. Some audience members that may exist outside of this design scope include news needs, YouTube video blogger content, etc.

# Problems
There are several problems with the VSE _current_ design that aren't immediately clear to people without some understanding of the nature of the Blender code paths. These include, but aren't limited to:
 1. **Interchange** Several of the open movies have required interchange with other pieces of software. This is fundamentally challenging both in the encoding but also in structure. Having files and media is one aspect that is challenging unto itself, but it is compounded by the need to itemize and communicate blueprints via Edit Decision List formats as well as Longitudinal Time Code (LTC) for audio related interchange.
 1. **Redoing / Repeating work** Given that the code paths in the VSE differ based on bit depth, and the bit depth is insufficient for proper pixel manipulations to match the compositor, and the fact that the VSE is essentially firewalled from the rest of Blender, it is very challenging to get the highest quality out of it. That is, to do the work at the highest quality, the work would need to be conformed in the compositor with the full 32 bit float paths. Sadly, even beyond getting the work into the compositor, any settings or numerical values won't match the output between the two. Finally, even if they did match, the pixel manipulations happening in the VSE are fundamentally broken, meaning blurs, dissolves, overs, _do not work properly_.
 1. **Performance** Even for limited efforts, the results were suffering from extremely poor performance. While Richard A has contributed invaluable work on the caching, which wasn't present prior, this needs to be extended further with background rendering.

# Whats (The Commandments) #
 1. **Offline / Always a Proxy, but Close** Thou shalt be an offline editor in all ways, not obsessing or dragging thee design in incorrect ways.
 1. **Plays Well With Others / Don't Attempt Nor Worry About Doing Everything** Thou shalt support an interchange / interoperability with thy neighbor. Thou shalt not misconstrue this rule to mean that all neighbors are equal, but rather consider industrial imaging neighbors only, such as Resolve, Nuke, Baselight, Lustre, Hiero, and such.
 1. **Blender Design Patterns / Not Reinventing the Wheel** Thou shalt leverage existing Blender workflow principles and design patterns.
 1. **Realtime Performance / Many Shots, No Waiting** Thou shalt move swiftly and implement design patterns that support said realtime in spite of Blinn's Law.
 1. **Precision Accuracy of Frames and Audio / A Slipped Frame is a Failed Project** Thou shalt never slip a frame or slide an audio track.
 1. **BINAC** **B**lender **I**s **N**ot **A**n **E**ncoder. Thou shall not worry about Quake 2 codecs, Second Life video formats, despite the Linden Dollars offered. Thou shall remember **Commandment Two**. Thous shalt treat still images as thy would treat thyself.
 1. **Blocking and Beats / Close Enough to Online is Great** Thou shalt focus on beats and blocking with **Commandment Five**. Thou shalt not lay nor mingle with pixel intercourse.
 1. **Strips as View / Interact and Serve Other Views**. Thou shall not be firewalled and share metadata.

# Hows #

## Listen Up ##
  - Integrate Longitudinal Time Code metadata and data where needed; audio has been incredibly important to the open movies, and work needs to be accomplished in other tools. This includes the aforementioned metadata and channels, but also accurate LTC burn in.
## Get In / Get Out / Get Around ##
  - Make interchange a priority to get into and out of Blender across all of the touch points. This helps to get edits to other tools such a Digital Audio Workstations and Digital Content Creation platforms, including external tools for colourist work etc.
  - Work toward an in-Blender interchange around the above. It should become trivial to use the data set in the shot composer in the compositor, share and cross interact with markers and beats, etc.
  - Transition the three VSE components from the firewalled VSE for use in other areas, making the code more well used and tested, as well as lessening technological burden of legacy areas. As some examples:
     - **Strip View** Migrate the strip UI to a strip viewer to aid in nodal compositing, grading workflows using a new compositor space type, etc.
     - **Strip View** Logging via use in conjunction with an augmented text editor.
     - **Strip View** Feedback and review of sequences and shot construction via an augmented text editor, and annotation writing on frames via a viewer etc.
     - **Updated Player Viewer** For UI interactions with variables such as moving things around visually in the viewer.
     - **Updated Player Viewer** For interaction with UI elements via nodal compositing.
     - **Updated Scopes** For use with cached node playblasting of shot regions.
     - **Updated Scopes** Merged with image viewing.
## Offline / Always a Proxy, but Damn Close ##
  - Establish a clear and well defined dual code path; one for *offline*, and the other for *online*, such that trade offs can be made under a clear design context. For the online code path, reuse and polish the highest quality code paths in the compositor. For the offline, establish clear code paths with performance as the top priority, and matching offline as closely as possible.
  - Half float. In order to support as-close-as-possible to online results, half float is required for proper linearization and offline manipulations. A custom log encoding flip flop could be used here to preserve bandwidth, at the cost of realtime flip flopping to and from scene referred linear. Likely sub-optimal in the latter case.
  - Variables, curves, and numerical values should strive to be 1:1 with their online counterparts, such as those values found in the compositor.
  - Looks / LUTs / ASC CDL values should be close, quantization notwithstanding, to full online quality.
## Plays Well With Others / Don't Attempt Nor Worry About Doing Everything ##
  - Interchange first and always. Support some forms of existing EDLs for interchange. Baseline reference for interchange support should be interactions with Hiero and Resolve.
  - Support / Carve out a Libre / Open Source variant of an EDL format. In the case of a focused Blender variant, aspire to keep it well documented for other projects to uptake. Update: OpenTimelineIO!
## Blender Design Patterns / Not Reinventing the Wheel ##
  - Do not upend existing Blender design patterns, and instead reuse concepts for the imagers' mental models. Example might be per shot nodal grading view as with Cycles nodal materials; one node view per shot.
## Realtime Performance / Many Shots, No Waiting ##
  - Make caching on by default, and cache at half float with proper pixel pipeline in place.
  - Extend cache with background threaded / GPU augmented rendering for the offline.
  - Any design facet that challenges performance should cede to performance. Remember, the vision is to be a strictly offline editor, meaning quality issues never end up in the final frame.
  - Not laden the design with GPU troublesome worries. While a great vision, compositor redesign failed miserably on this front. Editing should provide a scalable path for even lower specification machines as again, the vision is strictly offline. Aka “Make it work with the CPU and everything else is bonus.”
  - No corner should be cut that mangles the interactions with the output. Nonlinear blending or ignoring colour transforms *is not an option*. Focus on keeping the work to be done once by making the offline preview as close as possible to the online, and in even some cases, good enough to render out and use as the final product for some projects.
## Precision Accuracy / A Slipped Frame is a Failed Project ##
  - Frame accuracy is a key tenet and should be a design focus for all things. 
  - Consider [LibLTC](https://github.com/x42/libltc) for audio time code.
  - Codec considerations must consider this design tenet. Problematic codecs with long GoPs should simply be out of scope.
## BINAC **B**lender **I**s **N**ot **A**n **E**ncoder ##
  - Still image formats are the preferred format, and first class citizens for ingestion.
  - Ingestion codecs should be limited to an extremely thin selection.
  - Alleviate developer strain due to codec woes; the exit point of the strip view is always an interchange format first, with an extremely thin selection of codecs for realtime playback / dailies. Candidates on the export codec front might include H264, ProRes, DNxHD, with FFv1 as the viable Libre variant.
  - All formats, as per **Commandment One**, be rendered to a half float, always-in-linearized-reference space format in consideration of **Commandment Four**.
## Blocking and Beats / Good Enough is Good Enough ##
  - The role of an offline NLE is to support swift creative choices regarding beats, blocking, and other such timing. As such, provided tools and import / export needs should focus on this facet. ** A Shot View is simply a time based view of the data **.
  - Import / export of above traits should be in accordance with **Commandment Two**. Markers, spline curves, adjustment sets, etc. should all be considered valuable assets subject to interchange.
## Strips View / Interact and Serve Other Views; Reborn as Shot View ##
  - Any redesign of the VSE should consider itself more akin to a view in the same way that the compositor, 3D view, UV / Image Editor, etc. extend and communicate internal data in different ways.
  - The redesign is an invaluable resource in:
    - NLE. Logging, editing, blocking, timing, one-light grading, syncing, etc.
    - Grading. Last phase of a traditional production cycle. One grade per shot would allow the strip view to work in conjunction with a new compositor view akin to the Cycles texture stack.
    - Conforming / Finishing. The process of assembling all final, archival frames into a single frame stack for pixel perfect 32 bit float blending, dissolving, cutting, etc.
    - Compositing. Useful for conforming as per above.
