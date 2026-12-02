# Open a book today

ToolBook is no longer sold. SumTotal ended sales, support, and activation of new installations on 31 December 2021. What you can open depends on which ToolBook the book was built with, and on whether you still have an installer.

## Native books

A native book is a `.tbk` file. It opens in the ToolBook version it was built for, or in a later ToolBook that still reads that file, or in the runtime that was shipped with it. You supply the installer and the book.

SumTotal's version list, as reported on the Wikipedia article "ToolBook", marks ToolBook 9.0 (2007) as the release that became a 32-bit product. ToolBook 1.0 was announced for Windows 3.0. For a book built before 9.0, plan on a Windows that can run that older program. **Unverified here:** this guide has not inspected those binaries, so "pre-9.0 means a 16-bit program" is a reading of that version-list line, not a test of the installers.

x64 Windows does not run 16-bit applications. Microsoft's support note is KB 896458. 32-bit Windows can run 16-bit Windows programs through NTVDM. 64-bit Windows has no NTVDM.

On a current Linux machine the practical route for a pre-9.0 book is a virtual machine, or a PC emulator, running a 32-bit Windows from the period that ToolBook version supported. Install ToolBook (or the runtime that came with the book) in the guest, then open the `.tbk`. Match the guest to the system requirements printed for that release. **Unverified here:** no installer was re-tested for this guide.

ToolBook 9.0 and later are the 32-bit line, so they are ordinary 32-bit Windows programs. The Knowledge Base that Denny Dedmore hosts says ToolBook 9.0 installs and runs on 64-bit Windows 10 and 11. License-key activation starts with ToolBook 9.5. On that page, a new install of 9.5 through 11.5 runs as a 30-day trial and then will not open without a key; there is no bypass; an installation that is already activated stays activated; versions older than 9.5 install without that key. The same page is where the post-EOL notes live, including the Repair Kit for a damaged book: <https://dennydedmore.com/toolbook/knowledgebase/kb/>.

## Web exports

A lesson published to DHTML is a set of browser files, not a `.tbk`. It does not run OpenScript. Open it in a browser of the era that export targeted. The Actions Editor scripts, if the book used them, are the part that was meant to run there.

## Sources

- Wikipedia, "ToolBook". End of sales, support, and new activation on 31 December 2021; 11.5 as the last version; 9.0 (2007) marked "Now a 32 bit product" on the version list that article attributes to SumTotal.
- Denny Dedmore, ToolBook Knowledge Base. Activation from 9.5 onward, the 30-day trial, already-activated installs, 9.0 on 64-bit Windows, and the statement that there is no activation bypass. <https://dennydedmore.com/toolbook/knowledgebase/kb/>
- *The Seattle Times*, 22 May 1990. ToolBook announced for Windows 3.0.
- Microsoft, "64-bit versions of Windows don't support 16-bit components, 16-bit processes, or 16-bit applications", KB 896458. <https://learn.microsoft.com/en-us/troubleshoot/windows-client/application-management/x64-windows-not-support-16-bit-programs>
- Microsoft, "NTVDM and 16-bit app support". NTVDM is how 32-bit Windows runs 16-bit Windows applications; it is not part of x64 or ARM Windows. <https://learn.microsoft.com/en-us/windows/compatibility/ntvdm-and-16-bit-app-support>
- Microsoft, "Running 32-bit Applications". 64-bit Windows runs 32-bit applications, and does not run 16-bit Windows applications. <https://learn.microsoft.com/en-us/windows/win32/winprog64/running-32-bit-applications>
