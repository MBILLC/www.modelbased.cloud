---
title: Libraries 

---

# Modelica Libraries

MBI LLC has experience with most [Modelica](https://www.modelica.org) Libraries currently available, both open source and commercial. We are working with our partners to introduce these libraries in the Americas and help our customers to become succesful users of them through training and solution services. When working with us, you have the advantage of working with local expert support in the same time zone region, training availability on-site and remote, and support in setting up efficient processes for model based design. 

Specialized and supported Modelica Libraries will make your journey to a model based digital product development process much easier and more efficient than startign from scratch.

### Modelica advantages

{{< content-container >}}

{{< block-left-aligned icon="/images/open_code.svg" alt="open code" title="Open Code">}}

The open code makes it easy for you to look at and understand the equations. It also makes it straight-forward to adapt to your own needs, and keep your core, product-specific IP private to your team. The openness beats proprietary solutions hands down on transparency and trust.

{{< /block-left-aligned >}}

{{< block-left-aligned icon="/images/modular.svg" alt="modular" title="Modular Structure">}}

Thanks to the modular, object-oriented structure of Modelica Libraries, you can flexibly reuse models. This works hand-in-hand with the open code to combine flexibility with easy of use. You achieve the benefits of resue without having to start from scratch.

{{< /block-left-aligned >}}

{{< block-left-aligned icon="/images/Gears.svg" alt="open interfaces" title="Open Interfaces">}}
Combine models from any library with other libraries: Modelica libraries tend to use compatible connectors when the physics are compatible. You can combine any Modelica library with  libraries from other domains for complete system simulation.

{{< /block-left-aligned >}}

{{< /content-container >}}


### Open Source Libraries

{{< content-container >}}
{{< block-left-aligned >}}
{{< responsive-image src="images/ProcessControl.webp" alt="IndustrialProcessControl" >}}

{{< /block-left-aligned >}}
{{< block-left-aligned title="The Industrial Control Library">}}


One advantage of the Modelica community is the availability of a number of high-quality open source libraries. MBI LLC supports the maintenance and improvement of some of these libraries, 
and makes sure that they are fully Modelica compliant and 100% cross-tool compatible. If you are discovering an open source library that covers your needs, MBI offers commercial support 
and development of improvements to such a library. Note that due to the open source nature, improvements should flow back to the upstream library source and available to the general public. 
Some libraries have been developed mostly for didactic purposes and are primarily aimed at students for getting started. 
<br>
The Industrial Control Library is one such library with a good starting point. MBI improved the documentation, fixed bugs, added examples, and is responsive to any bug reports filed. We 
coordiante with the upstream library owners about pull requests. However, universities don't have the bandwidth and funding to to review PRs regularly, so the latest and most thoroughly tested
version is available on the library's own site, linked below. In Modelon Impact, you can directly import it as a project. 

If and existing open source library does not fulfill your needs, MBI has a broad portfolio of high-quality commercial libraries available that supported, maintained, und have 
receptive developers that are available to develop private and general availability add-ons to those libraries. 
<br>
The library site <a href="https://industrialcontrol.modelbased.cloud">industrialcontrol.modelbased.cloud</a> documents the current release: every class of the library and of its test library with its parameters and documentation, the release notes, the BSD 3-Clause license, and the regression test report of the release, run on Modelon Impact, with the result of every check.
{{< /block-left-aligned >}}
{{< /content-container >}}
{{< content-container >}}
{{< block-left-aligned >}}
{{< responsive-image src="images/RequirementsLib1.webp" alt="Requirements Library" >}}

{{< /block-left-aligned >}}
{{< block-left-aligned title="The Requirements Library">}}
The Requirements library is a Modelica package for stating requirements formally and for judging a simulation against them. Its blocks implement a temporal logic over simulated signals: time locators select the periods in which a requirement applies, 
check blocks evaluate conditions in fixed or sliding windows, and a verdict type records whether a requirement was violated, satisfied or never decided. The structure descends from the Modelica_Requirements library presented in 2015, which in turn follows 
the FORM-L language developed at EDF, where a requirement has a where, a when, a what and a how well. FORM-L has been superceded by CRML, also developed by EDF, during the same research project in which the original Modelica_Requirements Library was developed. 
The current Library has been updated to the principles presented in the CRML language, but does not directly interface with it. Beyond conditions on transient signals, the library offers spectral checks (FFT), step-response metrics, 
requirements checking for steady-state design, eigenvalue checks over a linearization, and violation statistics for long runs, that is, how often, for how long and by how much a requirement was violated.
<br>
A tool to integrate the Requirements Library into an agent driven, highly automated requirements verification process is available commercially from MBI. It is currently in alpha-testing and availabel on request for selected customers. It conects with all commercial 
Requirements Management tools that support import and export of requirements in the standard REQIF exchange xml format. 
<br>
The library site <a href="https://requirements.modelbased.cloud">requirements.modelbased.cloud</a> documents the current release: every class of the library with its parameters and documentation, the User's Guide and release notes, the BSD 3-Clause license, and the regression test report of the release, run on Modelon Impact, with the result of every check.
{{< /block-left-aligned >}}
{{< /content-container >}}

### Custom Libraries and Library extensions

MBI's founder has more than 25 years of experience in developing Modelica library and is the key architect of several of the commercially most successful Modelica Libraries. If you have development needs to extend either an open source, or a commercial library, or you even need a library developed from scratch, MBI will be able to help you with a dedicated team of experienced library developers. For commercial libraries, we work closely with most developers of commercial libraries to explore both dedicated and general availability Library add-ons.

For more information, please fill in the [contact form](/Company/) or {{< appointment >}}

<!-- To do: Specific Libraries  add Modelica Buildings, Industrial Control Systems, MPC in the future, Requirements in the future, PlanarMechanics, add links? -->