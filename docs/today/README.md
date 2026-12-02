# Opening a book today

ToolBook is no longer sold. SumTotal ended sales, support, and activation of new installations on 31 December 2021. Wikipedia states the date. Denny Dedmore's knowledge base states the practical result: activation servers are not there, a new install of the versions that require a key will not stay unlocked, and an install that was already activated stays activated. He also writes that there is no bypass. This guide does not describe workarounds.

What you can open depends on which ToolBook the book was built with, and on whether you still have an installer. This guide does not include installers, runtimes, or sample books.

## Which generation you have

The version eras are in [Versions](../ecosystem/versions.md). The part that matters for a machine:

SumTotal's version list, as reported on the Wikipedia article, marks ToolBook 9.0 (2007) as the release that became a 32-bit product. ToolBook 1.0 was announced for Windows 3.0. For a book built before 9.0, plan on a Windows that can run that older program. **Unverified here:** this guide has not inspected those binaries. "Pre-9.0 means a 16-bit program" is a reading of the version-list line ("now a 32 bit product" at 9.0), not a test of the installers.

x64 Windows does not run 16-bit applications. Microsoft's support note is KB 896458. 32-bit Windows can run 16-bit Windows programs through NTVDM. 64-bit Windows has no NTVDM.

On a current Linux machine the practical route for a pre-9.0 book is a virtual machine, or a PC emulator, running a 32-bit Windows from the period that ToolBook version supported. Install ToolBook, or the runtime that came with the book, in the guest, then open the `.tbk`. Match the guest to the system requirements printed for that release. The Sofia notes, for the Instructor generation they describe, list Windows 3.1, 95, 98, and NT. That is one generation's requirements, not a rule for 8.1 or for 1.53. **Unverified here:** no installer was re-tested for this guide.

ToolBook 9.0 and later are the 32-bit line, so they are ordinary 32-bit Windows programs on a 64-bit host. Dedmore's knowledge base says 9.0 installs and runs on 64-bit Windows 10 and 11. License-key activation starts with 9.5. On that page, a new install of 9.5 through 11.5 runs as a 30-day trial and then will not open without a key. Versions older than 9.5 do not use that key. 11.5 from the original package wants Patch 4 afterward; the knowledge base is where he describes the patch.

His site is also where the downloads he saved are indexed: the product, patches, Neuron, the runtime, LiveXtensions. Whether a given file is licensed for you is between you and whatever license you had. The index is a preservation of the support site, not a new grant.

## Native book, web export, Neuron

A `.tbk` opens in ToolBook or the runtime. OpenScript runs.

A directory of HTML next to images is a DHTML export. Open it in a browser of the era that export targeted. The Actions Editor sequences are the scripts that were meant to run there. `to handle buttonClick` will not.

A native book that was delivered through the browser in the Neuron years needs Neuron and a browser that still loads that plug-in, or you open the `.tbk` in ToolBook and skip the plug-in. Neuron was removed from the product at ToolBook 11, on the Wikipedia version list. The knowledge base still indexes the add-on for the years that used it.

## If the book is damaged

Dedmore's knowledge base describes a Repair Kit that copies objects, pages, backgrounds, and resources into a new book, and it describes the older habit of copying pages by hand into a blank book. Use the knowledge base for the procedure. This page only needs you to know the failure is a known one ("the last save was interrupted" is the sort of message the support notes discuss) and that the remedy is a ToolBook operation, at Author level, in a version that can open the file at all.

## What this guide will not help with

Finding a leaked installer, defeating activation, or recovering a password stored in someone else's book. The knowledge base says activation has no bypass. Password recovery is out of scope here on purpose.

## Sources

- Wikipedia, "ToolBook". 31 December 2021; 9.0 as the 32-bit release on the version list; Neuron retired at 11. <https://en.wikipedia.org/wiki/ToolBook>
- Denny Dedmore, ToolBook Knowledge Base. Trial, activation from 9.5, already-activated installs, no bypass, 9.0 on 64-bit Windows, Patch 4, Repair Kit. <https://dennydedmore.com/toolbook/knowledgebase/kb/>
- *The Seattle Times*, 22 May 1990. ToolBook announced for Windows 3.0.
- University of Sofia, "Toolbook". System requirements for the Instructor generation that page describes.
- Microsoft, "64-bit versions of Windows don't support 16-bit components, 16-bit processes, or 16-bit applications", KB 896458. <https://learn.microsoft.com/en-us/troubleshoot/windows-client/application-management/x64-windows-not-support-16-bit-programs>
- Microsoft, "NTVDM and 16-bit app support". <https://learn.microsoft.com/en-us/windows/compatibility/ntvdm-and-16-bit-app-support>
- Microsoft, "Running 32-bit Applications". 64-bit Windows runs 32-bit applications and does not run 16-bit ones. <https://learn.microsoft.com/en-us/windows/win32/winprog64/running-32-bit-applications>
