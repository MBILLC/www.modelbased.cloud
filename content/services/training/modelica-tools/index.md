---
title: Modelica Tools for the NAFEMS Course
description: How to get a free or evaluation version of a Modelica tool for the NAFEMS e-learning course "Introduction to System Simulation with Modelica".
# Unlisted for now: the page is built and reachable by its URL, but it is kept
# out of the sitemap, RSS feeds and all page lists. Remove the next four lines
# to publish it normally.
build:
  list: never
sitemap:
  disable: true
---

## Getting a Modelica Tool for the NAFEMS Course

This page collects the ways to get a free or evaluation version of a Modelica tool for participants of the NAFEMS e-learning course
[Introduction to System Simulation with Modelica](https://www.nafems.org/training/e-learning/introduction-to-system-simulation-with-modelica/).

The course is tool independent. To follow the lectures and do the exercises you need a Modelica tool that

 - fully supports the Modelica Standard Library (MSL), version 4.0 or later,
 - lets you build models graphically, by connecting components in a diagram, and
 - lets you write and edit Modelica code as text.

Desktop and cloud-based tools both work. Please have your tool installed, or your account activated, before the first session, and work
through a short getting-started tutorial for it, so that the live sessions can be spent on modeling and not on installation issues.

*The information on this page was last checked in November 2026. Trial conditions change, the linked vendor pages are always the reference.*

## Overview

| Tool | What you can get | Runs on | How to get it |
|---|---|---|---|
| [Modelon Impact](#modelon-impact) | Time-limited license for course participants | Web browser, nothing to install | Request from MBI |
| [OpenModelica](#openmodelica) | Free and open source, no time limit | Windows, Linux (macOS with limitations) | Direct download |
| [Dymola](#dymola) | Free trial version with limited model size | Windows | Download after registration |
| [Wolfram System Modeler](#wolfram-system-modeler) | Free 30-day trial | Desktop | Sign up with a Wolfram account |
| [MapleSim](#maplesim) | Instant evaluation on a hosted desktop | Web browser, nothing to install | Evaluation request form |
| [Rumoca](#rumoca) | Free and open source, text based | Web browser, VS Code, command line | Online playground or direct install |

If you have no preference and no tool yet: Modelon Impact is the tool used in the course demonstrations and needs no installation, and
OpenModelica is the option that stays free after the course.

## Modelon Impact

[Modelon Impact](https://modelon.com/modelon-impact/) is a cloud-based Modelica platform that runs in the web browser, so there is nothing to
install and no compiler to set up. It is the tool used for the demonstrations in the course.

 - **Course license:** Participants of the course can get a time-limited license for Modelon Impact through MBI. Send an e-mail to
   [info@modelbased.cloud](mailto:info@modelbased.cloud) with your name and organization, and mention the NAFEMS Modelica course. Please
   ask a few working days before the first session.
 - **Evaluation for your organization:** Independent of the course, Modelon offers a free evaluation period to qualified organizations.
   It starts with a [demo request](https://modelon.com/request-a-modelon-impact-demo/); you can also
   [book an appointment](/Company/) with MBI, we are a Modelon Impact reseller.
 - **Universities:** Modelon has discounted pricing for teaching and research, see
   [Modelon for academia and research](https://modelon.com/industries/academia-research).
 - **Getting started:** The [Modelon Help Center](https://help.modelon.com/) has tutorials and the product documentation.

## OpenModelica

[OpenModelica](https://openmodelica.org/) is a free and open source Modelica environment developed by the Open Source Modelica Consortium.
There is no trial period and no registration. The graphical editor is called OMEdit.

 - **Windows:** Download the installer for the latest official release from the
   [Windows download page](https://openmodelica.org/download/download-windows). At the time of writing this is version 1.27.1.
 - **Linux:** Packages for Debian and Ubuntu and instructions for other distributions are on the
   [Linux download page](https://openmodelica.org/download/download-linux).
 - **macOS:** There is no official release for macOS, the official Mac builds ended with version 1.16. The
   [Mac download page](https://openmodelica.org/download/download-mac/) offers an experimental build for macOS 13 or newer on Apple Silicon
   and Intel, and describes the alternatives, for example running the Linux version in Docker. If you are on a Mac and want a setup that
   simply works, a browser-based tool is the easier choice for this course.
 - **Modelica Standard Library:** OpenModelica installs the MSL through its built-in package manager. Make sure that version 4.0 or later is
   the one that is loaded.
 - **Getting started:** See the [OpenModelica User's Guide](https://openmodelica.org/doc/OpenModelicaUsersGuide/latest/), in particular the
   chapter on OMEdit.

## Dymola

[Dymola](https://www.3ds.com/products/catia/dymola) by Dassault Systèmes is a commercial Modelica environment for the desktop.

 - **Free trial version:** Dassault Systèmes offers a
   [free trial version of Dymola for Windows](https://www.3ds.com/products-services/catia/products/dymola/trial-version/). You register with
   a form and then download the installer.
 - **Restrictions:** The trial version has the functionality of Dymola Standard, with two limits: large models cannot be simulated, and a
   model may contain only one call to an external function. The models built in this course are small, the exercises should fit.
 - **C compiler:** On Windows, Dymola needs a separately installed C compiler to translate models. The free editions of Microsoft
   Visual Studio work, the Dymola installation guide lists the supported compilers. Plan a little time for this step.
 - **Full evaluation and Linux:** For a time-limited license of the full version, or for Dymola on Linux, contact a Dymola reseller or
   [dymola.sales@3ds.com](mailto:dymola.sales@3ds.com).
 - **Universities:** Dymola has academic and student license types. If you are at a university, ask your software licensing office first.

## Wolfram System Modeler

[Wolfram System Modeler](https://www.wolfram.com/system-modeler/) is a commercial desktop Modelica environment that can be used on its own
or together with Mathematica and the Wolfram Language.

 - **Free trial:** Wolfram offers a [30-day free trial](https://www.wolfram.com/system-modeler/trial). You sign in with a Wolfram account
   to start it. Thirty days is a good fit for a four-session course, so start the trial shortly before the first session and not weeks
   ahead.
 - **Site licenses:** Many universities and some companies have a Wolfram site license that includes System Modeler. Wolfram describes
   [how to request access](https://support.wolfram.com/69353) in that case.
 - **After the trial:** There are lower-priced [student](https://www.wolfram.com/system-modeler/pricing/students) and
   [personal](https://www.wolfram.com/system-modeler/pricing/personal/) licenses.
 - **Getting started:** Wolfram lists videos, a tutorial and free on-demand training under
   [How can I get started with Wolfram System Modeler?](https://support.wolfram.com/39141)

## MapleSim

[MapleSim](https://www.maplesoft.com/products/maplesim/) by Maplesoft is a commercial system-level modeling tool built on the Maple
computer algebra system.

 - **Instant evaluation:** Maplesoft offers an
   [instant MapleSim evaluation](https://www.maplesoft.com/products/maplesim/maplesim-instant-evaluation). After you fill in a form, MapleSim
   starts on a hosted Windows desktop that you use through your browser, with nothing to install. The form asks whether you are a
   commercial, government, academic or student user.
 - **Check before you choose it for this course:** MapleSim uses many components from the Modelica Standard Library and can import and
   export Modelica code, but it has its own modeling environment and is not a general-purpose Modelica editor in the way the other tools
   on this page are. Maplesoft's public documentation does not make it easy to see which MSL version the current release supports, or
   whether the evaluation period covers the whole course. Please confirm both with Maplesoft before you rely on it. If you already use
   MapleSim at work, you can follow the concepts of the course with it, but expect to adapt some of the exercises.

## Rumoca

[Rumoca](https://github.com/CogniPilot/rumoca) is a young open source Modelica compiler written in Rust, maintained by the non-profit
CogniPilot Foundation. It is free to use.

 - **In the browser:** The [online playground](https://rumoca.cognipilot.org/) lets you edit and simulate Modelica code without installing
   anything.
 - **On your computer:** Rumoca is available as the "Rumoca Modelica" extension for Visual Studio Code, as a Python package
   (`pip install rumoca`), and as prebuilt command line binaries for Windows, Linux and macOS. See the
   [installation guide](https://cognipilot.github.io/rumoca/user-guide/getting-started/installation.html).
 - **Suitability for this course:** Rumoca works from Modelica text and is tested against MSL 4.1, but it has no graphical diagram
   editor of the kind the exercises assume, and the project itself says that it is not yet a full replacement for mature tools such as
   OpenModelica or Dymola. We do not recommend it as your only tool for the course. It is an interesting second tool for trying out
   small textual models, especially if you already work in VS Code.

## Other Modelica tools

Any other tool that meets the three requirements at the top of this page will work as well. The Modelica Association maintains a
[list of Modelica tools](https://modelica.org/tools).

## Questions

If you are unsure which tool to choose, or if you run into problems getting access, write to
[info@modelbased.cloud](mailto:info@modelbased.cloud) before the course starts.
