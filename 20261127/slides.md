---
theme: nord
routerMode: hash
colorSchema: dark
# Image from a curated Unsplash collection by Anthony
# like them? see https://unsplash.com/collections/94734566/slidev
background: /images/parrish-freeman-cover.jpg
overlay: 0.9
# some information about your slides (markdown enabled)
title: A journey to sovereignty
info: |
  Making it simple to have your private digital life 
  to stay private

  2026-11-27 | Nerdnite Strasbourg

  Learn more [on the repo](https://github.com/hyamanieu/simple-sovereign-digital-life)
# apply UnoCSS classes to the current slide
class: text-center
# https://sli.dev/features/drawing
drawings:
  persist: false
# slide transition: https://sli.dev/guide/animations.html#slide-transitions
transition: slide-up
# enable Comark Syntax: https://comark.dev/syntax/markdown
comark: true
# duration of the presentation
duration: 20min
hideInToc: true
---
# A journey to sovereignty

## How to keep your data **private**


<div class="absolute left-30px bottom-30px">
Nerdnite Strasbourg | 2026-11-27
</div>
<div class="absolute right-30px bottom-30px">
H.-Y. AMANIEU
</div>
---
transition: fade-out
layout: default
---
# Who am I?

I am **Yanis**, I have a PhD in materials science and I've been working on digitizing a factory mostly using *open-source software* (OSS)

I strongly believe **decentralization** and **cooperation** are two means of bettering society while keeping a balance of **power**. 

<v-click> 

And a successfull OSS project is defined by being at a center of a *cooperative* community, and used & served by the *many* rather than the *one*.

</v-click>

---
transition: slide-up
layout: center
hideInToc: true
---

# What is this presentation about?

## <carbon-arrow-right /> Reduce digital dependency on American corporations

---
transition: slide-up
layout: fact
---

# Why?

**Unprecedented power cencentration in the hands of a few**

---
transition: slide-up
layout: center
hideInToc: true
---


<div class="text-center">
<img class="h100 m-auto rounded-md drop-shadow-md" src="/images/Cambridge_Analytica_protest_Parliament_Square1.jpg">
</div>

Cambridge Analytica scandal

---
transition: slide-up
layout: two-cols-header
hideInToc: true
---

<v-click>

**Cloud-act consequences:** cut off from e-mails and banking systems

**Follow-up:** European organizations moving away from American providers


</v-click>

::left::
<div class="text-center">
<img class="h80 m-auto rounded-md drop-shadow-md" src="/images/Francesca_Albanese.jpg">
<div v-after>Albanese, UN special rapporteur</div>
</div>


::right::

<div class="text-center">
<img class="h80 m-auto rounded-md drop-shadow-md" src="/images/judge_nicolas_guillou.jpg">
<div v-after>Guillou, ICC judge</div>
</div>


<!-- Francesca Albanese and Nicolas Guillou. The ICC, the Bundeswehr moved from Microsoft Office to openDesk, a Nextcloud-based solution. The Netherlands building NixOS, a Linux-based OS. The Austrian armed forces moved from MO to LibreOffice-->

---
transition: slide-up
layout: image-right
image: /images/Elon_weed.jpg
hideInToc: true
---

## Personal decision of unnaccountable billionaires become world-wide public policy
---
transition: slide-up
layout: image-left
image: /images/couchsurfing-paywall.png
hideInToc: true
---

# Vendor lock-in
**Counting on**
- inertia
- lack of alternatives
- emotional attachment to your personnal data

<!-- Speak about Google and the 15GiB wall where gmail and Google Photos are bundled together -->

---
transition: slide-up
layout: quote
hideInToc: true
---

 # "Every time you spend money, you're casting a vote for the kind of world you want."
 Anna Lappé, Small Planet Institute co-founder

---
transition: slide-up
layout: full
hideInToc: true
---

# My own reasons 

## 🫰 Upcoming deadlines 
Google One and LastPass Family totaling 75€.


## 👨🏼‍👦🏼 Google knowing everything about my family
even maybe my DNA

---
transition: slide-up
layout: full
hideInToc: true
---

# What I needed

- **Simplicity:** no maintenance, intuitive UI
- **Syncable** and **Sharable** data
- Photo gallery and albums
- A password manager

# What I didn't know I needed

- Complete privacy
- Note taking
- Task management
- Private video conf

---
transition: slide-up
layout: full
hideInToc: true
---

# Step 1: The password manager
*A low hanging fruit.*

LastPass costs tons of money and only stores passwords.

- **Bitwarden** and **Passbolt**: 
  - self-storage = maintenance
  - Cloud licenses still felt too expensive
- **KeePass**: no simple online sync (or so I thought)
- **Nextcloud Password** and **Proton Pass**: ~> Step 2

---
transition: slide-down
layout: full
hideInToc: true
---

# Step 2: Data and photo storage

- pCloud 🇪🇺: very cheap + no audit = sketchy
- proton Suite, Infomaniak 🇨🇭: excellent, but expensive and centralized
- Nextcloud host:
  - Murena Workspace 🇫🇷
  - Nextcloud GmbH 🇩🇪
  - <span v-mark.circle.green="1">Hetzner Storage Share 🇩🇪</span> <v-click next> <span v-mark.underline.red="1">5€/month</span> </v-click>

---
transition: slide-up
layout: full
---

# Step 1: The password manager

- **Nextcloud Password**: simplest solution
- <span v-mark.circle.green="1">**KeePass**</span>: file-based and syncable over NextCloud

<div v-click="2">

| Tool | Usage |
|------|-------|
| KeePassXC | Desktop + Browser extension w/ Nextcloud client |
| Keepass2Android* | Android |
| Tusk* | Browser extension w/o Nextcloud client |

</div>
<div v-click="3" class="absolute left-30px bottom-30px">

\* *note: on Nextcloud, advised to create a separate account. Also compatible with Google Drive, Dropbox, and onedrive.*

</div>

<!-- KeePass was used as it works offline as long as I have a local copy of the file -->

---
layout: full
---

# Step 2: Data and photo storage

<span v-mark.box.green="1">**Nextcloud**</span>

<v-click next>

## Cool things that came with it

- *Federated ID:* I can share data with any Nextcloud user, *no matter their host!*
- *Face recognition:* ran locally within 40 minutes on 11k photos
- Root folder *encryption* possible
- end-to-end *folder-based encryption* (before: Boxcryptor, a Freemium)
- Note, Talk, Tasks, Forms, Calendar, Contacts, Appointment manager... all between your instance and your device

</v-click>

<!-- Who has created a Google account for a team project although it's not their main? -->
---
transition: slide-left
layout: full
hideInToc: true
---

# Moving all my data: Passwords
*~1 hour*

```mermaid
flowchart LR
    A[Lastpass CSV Import] --> B[KeePassXC CSV Import] --> C[.kdbx saved on Nextcloud sync folder]
```

*Note: notes and bank cards aren't moved*

---
transition: slide-left
layout: full
hideInToc: true
---

# Moving all my data: Google Photos
*the least fun ~couple of days*

Enable the [Memories app](https://memories.gallery/) on Nextcloud

```mermaid
flowchart LR
    A[Google Takeout] --> B[decompress locally] --> 
    C[adapt Laggner's script *] --> D[execute to copy into synced folder] 
    --> E[send generated script to Hetzner's support]
```

<div class="absolute left-30px bottom-30px">

\* www.laggner.info/posts/migrating-photos-from-google-to-nextcloud/

</div>
<!-- Script had to be adapted because of a mix of German/English/French naming conventions-->

---
transition: slide-left
layout: statement
hideInToc: true
---

# Moving all my data
## Google, Dropbox, and local
*Not fun either*

Just copy and paste 🙃

<!--
I used Mistral Vibe to review data structure of all my synced data to create a new architecture on my fresh Nextcloud account.

Well it did a very average job, but it still helped.
-->

---
transition: slide-left
layout: statement
hideInToc: true
---

# Moving the last bits
## Calendar and contacts
easy with... 

**[DavX](https://www.davx5.com/)**



## Step 3 <carbon-arrow-right />

---
transition: slide-up
layout: section
---

# Step 3: my phone's OS

/e/OS

---
transition: slide-up
layout: quote
hideInToc: true
---

# "/e/OS is to Android what Ubuntu is to Linux"
some LLM

---
layout: image-left
image: /images/newPipe-sideloading-warning-androidauthority.com.jpg.webp
hideInToc: true
---

Google planned to disallow apps **even outside of Google Play** to be installed by uncertified developers.

*Massive backlash*: Google abandonned the idea.

Still, Google has a **monopoly** on **Android OS**

---
transition: slide-up
layout: default
hideInToc: true
---
# My steps
*~ couple of days*

1. It's an OS:
  - Phone compatibility? <carbon-arrow-right/> Pixel 8
  - data wipe-out
  - Simple design, up and running with minutes 
2. Syncing Cal and contacts: install DavX
 
  Google <carbon-arrows-horizontal/> /e/OS/ <carbon-arrows-horizontal/> NextCloud


3. Using /e/OS as the *main* WhatsApp device was an issue. I first used it as a secondary device.

**It worked at some point🤷.**

4. Spending hours to make my banking app and Galaxy watch work (I failed)

---
transition: slide-up
layout: image-right
image: /images/advanced_privacy.png
hideInToc: true
---
# pros

- Built-in privacy solutions
- Intuitive design
- Degoogled by default, but still Google-compatible

---
transition: slide-up
layout: default
image: /images/advanced_privacy.png
hideInToc: true
---
# Cons

## 1. All WearOS devices aren't compatible

alternative: Garmin

## 2. Difficult contactless payment

## 3. Banking apps

Most verify device integrity using Google's Play Integrity API

<div v-click>

Easy to use by bank app developpers...

</div>


<div v-click>

... but only compatible with Android

</div>

<div v-click>

There exists a **standard** Android hardware attestation API. 

*Solution*: use the website.

**And tell our banks to use the standard rather than Google's solution.**


</div>

---
layout: default
hideInToc: true
---
# To sum up

## 1. Nextcloud hosted by Hetzner for private data

## 2. KeePass as password manager

## 3. /e/OS as phone OS

---
hideInToc: true
---

# What's left?
*for me*

- Still using **gmail**. Alongside 5 other boxes, including **protonmail**.
- Still using **Google Calendar**. Sharing a calendar means others' must still switch to any Nextcloud provider

---
layout: default
---

# What about non-nerds?
*Want a simple solution within minutes?*

<span v-mark.underline.orange>Keep Android or iOS. Use a VPN (proton), use Brave.</span>

<v-click next>

<span v-mark.underline.orange="2">Move away from Google products/Microsoft 365:</span>

<div class="grid grid-cols-[1fr_auto_1fr] items-center gap-8 mt-10">

  <div class="border-2 border-white/30 rounded-xl p-6 text-center">
    <div class="text-3xl font-bold mb-3">Murena Workspace</div>
    <p>Nextcloud-based, user-focussed.</p>
    <p> Use Nextcloud-password.</p>
  </div>

  <div class="text-7xl font-bold">OR</div>

  <div class="border-2 border-white/30 rounded-xl p-6 text-center">
    <div class="text-3xl font-bold mb-3">Proton Suite</div>
    <p>Still centralized, but owned by a foundation and serious on data privacy.</p>
    <p> Adds a VPN and an LLM (luma).</p>
  </div>

</div>


It costs nothing to try, ~130€/year for storage > 500GiB

</v-click>

---
layout: cover
# Image from a curated Unsplash collection by Anthony
# like them? see https://unsplash.com/collections/94734566/slidev
background: /images/andrew-neel-qa.jpg
hideInToc: true
---

# Q&A

<Toc columns="3"/>