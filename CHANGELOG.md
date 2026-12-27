# What's new in PileTrix Studio

Every release of PileTrix Studio in the Microsoft Store, newest first. The same notes are on the website at
https://www.piletrix.com/whats-new/, which is the authoritative copy; this file mirrors it for readers of this repository.

## Version 12.063 (December 27, 2026)

Sand and layered soil modelled more closely, and drilled shafts in clay by FHWA's 2018 manual. Projects saved by an earlier version give updated results when you run them again.

### Improved

- **Sand follows the published p-y curves more closely.** Its lateral resistance between about one and five diameters down is up to a quarter lower than in earlier versions, so a pile that relies on that depth can deflect more.
- **Cyclic loading in sand** follows the published chart too.
- **Layered soil is read layer by layer.** The stress at a depth is the weight of the soil actually above it, with or without a water table, and a sand's stiffness is taken at its actual depth. Lateral deflections can move either way.
- **A drilled shaft's side friction in clay** follows the 2018 edition of the FHWA's drilled shaft manual: higher in soft clay, up to a quarter lower in stiff.
- **Uplift is carried by side friction and weight alone.** The tip no longer adds to it, and the program says when a pile pulls out.
- **Axial results** move slightly everywhere, the most in short shafts through layered soil.
- **Your saved projects open as before.** Run each one again before you rely on its results, lateral and axial.

### New

- **cu Test** on the Soil tab states whether a clay's strength is from a CIUC, UU or UC test, and **Gradation** whether a sand with a blow count is clean or silty. Existing layers read CIUC and Clean.

In the Microsoft Store as version 12.0.63.0.

## Version 12.061 (December 21, 2026)

Wood poles by ANSI O5.1-2017, projects opened at once, and Pro projects saved to your own computer.

### New

- **Wood poles follow ANSI O5.1-2017** (Pro) — Western red cedar is a species of its own, class 10 is offered, and a Custom species takes the dimension table you choose.
- **A project holding Pro content saves to a file on your computer** with an active Pro subscription, with everything in it. Opened without Pro, it opens without that content, says what was left out, and is never saved over.
- **New opens a project at once.** Its name, client, site and scope go in Edit Project… whenever you like: the same whole form for a project in the cloud or a file.

### Improved

- A save to the cloud shows its progress and can be cancelled, so a large project saves reliably.
- Delete from Cloud deletes the open project's design, never a whole job.
- The Monte Carlo histogram's count axis starts at zero, the inputs table shows each layer's name in full, and a screen reader reads every field by its label.

In the Microsoft Store as version 12.0.61.0.

## Version 12.055 (December 13, 2026)

Directly embedded wood and steel poles, parametric and Monte Carlo studies, and your own AI assistant in place of the AI Assistant window.

### New

- **Directly embedded wood and steel poles** (Pro) — a pole set in a backfilled hole as its own foundation: the pole's taper followed node by node, ASCE MOP 161's three backfill cases, the pole checked along its embedment by ASCE MOP 141 or ASCE/SEI 48-19, its capacity ratio against the soil's factored ultimate resistance, your movement limits on Service cases, a load at a height turned into groundline loads, and Find Embedment for the least embedment that passes. [More](https://www.piletrix.com/pro/#poles)
- **Parametric and Monte Carlo studies** (Pro) — sweep one or two inputs as a curve or a heat map, or give the uncertain inputs a distribution and read the probabilities, the inputs that drive the result and fragility curves. Each is a full analysis, run on every core. Two tutorials with pictures of the program are in the User's Manual. [More](https://www.piletrix.com/pro/#studies)
- **Your own AI assistant, in place of the AI Assistant window** — connect the assistant you already use, such as Claude: with your permission it reads the pile analysis open on your computer and its results (each case's equilibrium audit in full, and the pushover results you have run), runs changed versions on copies of your project with PileTrix Studio's own analysis, and proposes one that only you can apply. It also searches the User's Manual and the engineering papers behind the methods. [See how](https://www.piletrix.com/#connect)
- **Worked examples** (free account) — Browse Projects lists examples you open as your own copy, kept in one of your own jobs.
- **File > Open Model File** — a pile analysis your AI assistant wrote to a file opens as a new project, checked by the program's own rules, with a progress window and Cancel.
- **Notices that fade** — a short line at the foot of the workspace says what just happened: a save, a finished run and its verdict, results out of date.

### Results that change

- A shaft in net axial tension is checked with the lower concrete shear strength of ACI 318-25 Table 22.5.5.1, where it had kept the strength of a shaft with no axial load.
- A voided prestressed pile's shear strength is worked on the width of its walls, not its full width.
- A state past the soil's ultimate capacity and far displaced fails the equilibrium audit, for every pile type, and turns its lamp red.

### Improved

- The title bar names a cloud project's job and model, and Browse Projects is the one way to open a cloud project.
- In SI units the Pushover chart reads in millimetres and kilonewtons.
- A project file is replaced whole when saved, so a failed save leaves the earlier file intact.
- The software the program is built on is updated, the Microsoft Store package carrying the .NET runtime that corrects a published security weakness; Help > About > Third-party notices lists each component with its license.

In the Microsoft Store as version 12.0.55.0. The User's Manual's section 10.2 describes directly embedded poles, sections 7.13 and 7.14 the studies (with tutorials in 13.3 and 13.4), and sections 11.7 to 11.9 your own AI assistant. It lists every correction since 12.029 in its version history.

## Version 12.029 (November 7, 2026)

A pile's head loads read from a StruTrix Studio structure, and the User's Manual rearranged.

### New

- **Loads > From StruTrix Studio** (Pro) — a load case reads its head loads from one support of a StruTrix Studio structure saved in the project's cloud job, under one of the structure's load combinations or one of its basic load cases, in the plane you choose: along X, along Y, or both, one load case in each. The latest saved version of the structure is read before every run, and you are told when it has changed. A Pro feature of PileTrix Studio; it needs your own StruTrix Studio subscription or trial as well. [How it works](https://www.piletrix.com/pro/#structure-link)

### Improved

- The User's Manual is rearranged in seventeen sections, with an engineering notice, getting started in ten minutes, a section on verifying the model and its results, and a tutorial, with pictures of the program, of a pile's head loads read from a StruTrix Studio structure.

In the Microsoft Store as version 12.0.29.0. The User's Manual's section 6.5 describes how a structure is read, and section 13.2 walks through it.

## Version 12.024 (November 1, 2026)

PileAxis is now PileTrix Studio, and the PDF submittal report is free for everyone.

### In this release

- **A new name, the same program** — PileAxis is now PileTrix Studio, the family name it shares with FoundaTrix Studio and StruTrix Studio. Your projects, files, cloud jobs, account and subscription are unchanged, and nothing needs to be done.
- **The PDF submittal report, free for everyone** (free; your firm's name and logo on it: Pro) — with no account needed: generate it from the Results tab after any run. Your firm's name and logo on it remain a Pro feature, shown grayed out with the reason until you have it.

In the Microsoft Store as version 12.0.24.0, the first release named PileTrix Studio. The releases below were named PileAxis.

## Version 12.022 (October 20, 2026)

An AI assistant runs what-if analyses on your computer, and only you apply what it proposes.

### New

- **What-if analyses on your computer** — turn it on in the account menu, and an AI assistant connected to your cloud can read the open pile analysis, run it and up to eight changed versions with PileTrix Studio's own analysis on copies of your project, and propose one to you. Only you can apply a proposal, from the new Assistant Requests pane, and one Ctrl+Z takes it back. The cloud only passes the requests along and runs no analysis itself. [See how](https://www.piletrix.com/#connect)

In the Microsoft Store as version 12.0.22.0.

## Version 12.020 (October 18, 2026)

One pass rule for every ratio, an account menu with messages, and AI assistants that work on your cloud projects.

### New

- **Your account menu** — click your avatar for who is signed in, Messages and Sign Out. A red dot means you have unread messages from RamisoftSolutions, such as release notes and service notices.
- **Work with an AI assistant** — an AI assistant you already use can connect to your cloud projects as you, search every project and model you can open in PileTrix Studio and FoundaTrix Studio, and create a pile analysis in a job from your geotechnical report, saved unrun for you to check and run.
- **Version History** shows which versions were saved through an AI assistant.

### Improved

- **One pass rule everywhere** — a demand-to-capacity ratio up to 1.02 passes on the status lamps, the Summary tab, the Governing Report, the PDF report and Run All alike, and a result that passes only within that 2% tolerance says so.
- The Summary's soil table no longer cuts off the word "Service".

In the Microsoft Store as version 12.0.2.0.

## Version 12.016 (October 16, 2026)

The first release in the Microsoft Store, then named PileAxis.

### In this release

- **Single drilled shafts and caissons** under combined axial and lateral loads in layered soil, free with no account and working offline.
- **The p-y method coupled with axial t-z and Q-z springs**, for every load combination at once.
- **Nine soil models**, layer by layer, under a water table that sets the effective stress, with AASHTO group p-multipliers per pile: Matlock soft clay, Reese stiff clay and sand, API sand, weak and strong rock, a linear soil, and your own tabular p-y curves (Pro)
- **ACI 318-25 section strength**: the axial-moment interaction and shear on a Mander-confined fiber section, with the pile's stiffness taken from the section's moment-curvature response, so cracking is analysed, not assumed.
- **The soil and the equilibrium, audited**: soil mobilization against a resistance-factored capacity, an independent global-equilibrium audit of every solution, and the governing case found separately for section strength, soil capacity, and deflection and settlement.
- **Driven precast pretensioned piles and steel H-piles** to ACI 318-25, PCI practice and AISC 360-22, with FHWA driven-pile axial capacity (Pro)
- **Pushover capacity curves** to failure: first yield, plastic hinges and curvature ductility (Pro)
- **The governing report and CSV export**, and the PDF submittal report with every input, result and reference, a Pro feature until version 12.024 made it free.
- **The AI Assistant**, which explains your results and methods, cites its sources and flags anything it cannot trace (Pro)
- **Several pile analyses per project**, Run All, undo and redo that reach back past a save, soil layers and load cases copied to and from a spreadsheet, Imperial and SI units, light and dark themes, and the full user's manual built in.
- **Cloud projects** with version history and a recycle bin, free with sign-in; organization sharing, cloud libraries of p-y curves and soil column models, project maps, site location lookup and site-boundary attachments (Pro)

In the Microsoft Store as version 12.0.1.0.
