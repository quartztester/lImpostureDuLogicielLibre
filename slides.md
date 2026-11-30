---
type: slide
title: The Imposture of Free Software / Aleks / JDLL 2026
slideOptions:
    backgroundTransition: 'none'
---

<style>
    a { font-weight: bold; color: #1c4ee1 !important; }
    img { border: none !important; box-shadow: none !important; background: none !important; }
    small { vertical-align: unset !important; }
    .reveal, #doc section {
        font-family: "Source Sans Pro", "Gotham", Open Sans, Helvetica, sans-serif !important;
        background-color: #fafafa !important;
        color: #333;
        position: unset;
    }
    #doc {
        max-width: unset;
        margin: 0;
        padding-left: calc(50% - 600px);
        line-height: normal;
        width: 95%;
        text-align: left !important;
    }
    #doc section {
        font-size: 1.2em;
        width: 1200px;
        height: 630px;
        text-align: left;
        inset: unset !important;
        transform: unset !important;
        text-align: left !important;
        padding-top: 1em !important;
    }
    .reveal {
        padding-left: 1em;
        padding-right: 1em;
        padding-top: 0.5em;
        padding-bottom: 0.5em;
        font-size: 2.4em;
    }
    section {
        top: unset !important;
    }
    section::before { display: none !important; }
    #doc section div {
        padding: 0 1em;
        position: relative;
        top: 0;
        left: 0;
        right: 0;
        transform: none !important;
    }
    .reveal h1, .reveal h2, .reveal h3, .reveal h4, .reveal h5, .reveal h6, #doc h1, #doc h2, #doc h3, #doc h4, #doc h5, #doc h6 {
        color: #333;
        font-weight: bold;
        font-family: "LIBERTARIO", "Gotham", Open Sans, Helvetica, sans-serif !important;
        margin: 0.2em;
    }
    .reveal h2, #doc h2 {
        color: dodgerblue;
    }
    .reveal section > div { position: relative; }
    .slides {
        width: 95% !important;
        text-align: left !important;
        inset: unset !important;
        transform: unset !important;
    }
    #doc p { margin: 20px 0 !important; line-height: 1.3 !important; }
    #doc li + li { margin-top: 0; }
    .slide-number > a { color: white !important; font-weight: bold !important; }
</style>

<center>
<h1 style="margin-top: 0.5em; line-height: 1.1em; font-size: 3.5em;">The imposture<br/>of free software</h1>

<br/>

<div style="font-size: 1.2em;">
<p>
<em>a.k.a: Is free software liberal or anarchist?</em>

<em>a.k.a: The free software hiding the forest of digital emancipation</em>

<em>a.k.a: Free software everywhere, freedom nowhere</em>

<em>a.k.a: JTFYI from people who treat free software as an end in itself,<br/>fucking hell, what exactly are we defending politically?</em>
</p>
</div>

<br/>

<h2 style="color: #333; text-align: center;">Aleks / JDLL 2026</h2>
<h3>Slides URL: <a href="https://link.infini.fr/imposture">link.infini.fr/imposture</a></h3>
</center>

<!-- English translation of the original French slides by Aleks (https://github.com/alexAubin/lImpostureDuLogicielLibre), shared under the same CNPL license. -->

---

## Why this talk

- **Deep exasperation with everything centered on free software, and with the lack of any political framing**
    - Already called out for at least 8-10 years, usually with kid gloves
    - e.g. Pyg @ RMLL 2018, *Can you do free software without a political vision?*
    - and plenty of others
- Title is 100% sincere, expect spice
- **Shake up the consensual coconut tree**: no, free software is not something that will revolutionize society
- New version of a "beta" talk given in October 2023 to non-technical people @ Coopaname

<br/>
<br/>
<br/>
<br/>

- I assume you are already aware of the stakes
- ... and that you think (or not?) that free software is fundamentally political
- **No, my point is not to say we should stop doing free software, but that we must go further**

---

## About me

<center>
    <img src="https://md.globenet.org/uploads/9ecf9821-a945-4212-8a84-128cfa90f235.png" style="width: 12em;"/>
    <img src="https://md.globenet.org/uploads/246f74ab-55f8-4024-92e3-6d14a46a47f4.png" style="height: 7em;"/>
    <img src="https://md.globenet.org/uploads/3c39b5df-1f5a-4ddf-8bdb-a48ddb29514f.png" style="height: 7em;"/>
    <img src="https://md.globenet.org/uploads/07eaa1fc-589a-48b5-af57-e2e0cf6c1ee9.png" style="height: 7em;"/>
    <img src="https://md.globenet.org/uploads/3cd069c9-8e0a-436c-b5f2-22b999b4e884.png" style="height: 7em;"/>
</center>

- Aleks, he/him
- White cisgender straight male engineer in his thirties
- IT worker in a Parisian worker cooperative, [Coopaname](https://coopaname.coop)
- Contributor/maintainer of the [YunoHost](https://yunohost.org) project (a Linux distribution to easily manage <small>(in theory)</small> digital services)
- Member of [Hackstub](https://hackstub.eu) (hackerspace @ Strasbourg) and [Alsace Réseau Neutre](https://arn-fai.net) / [Sans-nuage](https://)
- I like stickers, memes and opossums
- Self-radicalized around age 18 by the parliamentary debates on Hadopi
- Formerly a turbo-free-software zealot




---

## The 4 freedoms


<div style="display: flex; margin: auto; width: 90%;">
    <div>
        <img src="https://md.globenet.org/uploads/bcfccd8e-d976-412a-ad27-9b28d96246e6.png" style="height: 10em; padding-right: 1em;" />
    </div>
    <div>
    <center>
        <img src="https://md.globenet.org/uploads/416db157-1a89-4292-97a4-d40a13244117.png"  style="width: 12em; padding-bottom: 1em;" />
    </center>
    <ol start="0" style="padding-right: 30px;">
        <li>the freedom to <strong>use</strong> the program, for any purpose;</li>
        <li>the freedom to <strong>study</strong> how the program works;</li>
        <li>the freedom to <strong>redistribute</strong> copies of the program;</li>
        <li>the freedom to <strong>improve</strong> the program and distribute those improvements.</li>
    </ol>
    </div>
    <div>
        <img src="https://md.globenet.org/uploads/dcdbbc12-f8f9-49c9-9ce8-8d7b8e96012a.png"  style="height: 10em;" />
    </div>
</div>

<br/>
<br/>

- Emerges in the 80s-90s: back then, **if you owned a computer, you \*were\* a developer**
- **"Legal hack"**: turning intellectual property against itself in the hope of creating a sort of "commons"
- In practice, formalized in licenses (GPL, MIT, BSD, Apache, ...) adopted by authors
- **Binary**: if it respects those 4 freedoms, it's free, therefore it's ethical, Good™ (otherwise → it's proprietary, therefore it's Evil™)

<center style="padding-top: 1em;">
    <strong>→ But do people actually turn to free software for "the 4 freedoms"?</strong>
</center>

---

## Free software: pillar of alt-tech (alternumérisme)

<table style="width: 100%; text-align: center;">
<tr>
<td style="width: 50%; text-align: center; border: none;"><strong style="background-color: #ddd; padding: 0.5em;">What people come to free software looking for</strong></td>
<td style="width: 50%; text-align: center; border: none;"><strong style="background-color: #ddd; padding: 0.5em;">The intention, the political ambition (?)</strong></td>
</tr>
<tr>
<td style="width: 50%; text-align: center; border: none;">
An alternative digital world<br/>
Computing that doesn't take the piss,<br/>that doesn't trigger an update right when you shut down the laptop,<br/>free of charge, that "gives back control", "ethical", "respectful"...
</td>
<td style="width: 50%; text-align: center; border: none;">
<img src="https://md.globenet.org/uploads/a5dd12e8-86aa-47c7-8412-2cdeed17054a.jpeg" style="height: 9em;" />
<img src="https://md.globenet.org/uploads/d8717aed-c192-4865-a17f-1aacffb73297.jpg" style="height: 9em;" />
<img src="https://md.globenet.org/uploads/574d7dc3-8bfe-4f3b-b7bb-3a819cc04c8b.png" style="height: 7em;" />
<br/>
"Free software people", "Commons", JDLL, RMLL, CdL, FOSDEM, ...
</td>
</tr>
<tr>
<td style="width: 50%; text-align: center; border: none;"><strong style="background-color: #ddd; padding: 0.5em;">What we sweep under the rug</strong></td>
<td style="width: 50%; text-align: center; border: none; "><strong style="background-color: #ddd; padding: 0.5em;">What free software *actually is*</strong></td>
</tr>
<tr>
<td  style="width: 50%; text-align: center;">
<center style="padding-bottom: 0.2"><strong>
Nothing in free software<br/>guarantees any "ethics" or emancipation
</strong></center>
<ul>
<li>If you "can't code", exactly one freedom concerns you: use</li>
<li><a href="https://linuxfr.org/news/les-drones-de-combat-americains-basculent-sous-linux">American combat drones running Linux</a>, social control, ... ?</li>
<li>GAFAM built thanks to free software</li>
<li>Nothing prevents coding toxic features</li>
<li>Shitty accessibility? (cf <a href="https://cstrobbe.gitlab.io/Liberte0/">collectif Liberté 0</a>)</li>
<li>Self-exploitation, dictator-volunteers</li>
<li>"If you don't like it, just contribute or fork"</li>
</ul>
</td>
<td style="width: 50%; text-align: center;"><img src="https://md.globenet.org/uploads/589a3da6-dd33-4a52-a296-b13e7742151b.png" style="height: 13em;" />
</td>
</tr>
</table>

---

## Free software: fine, OK

Very easy to set up, "low-friction"

Code transparency
  - → anyone can audit the code → security
  - → if there's something malicious, it will eventually be spotted

~Free of charge

You can <small>(if you have the means)</small> fork to get rid of a vendor that goes off the rails or goes out of business
  - → ~independence
  - → ~longevity

---

## Open source: was "free" already too political?

<center style="padding-top: 1em;">
    <img src="https://md.globenet.org/uploads/3ee70359-aea0-497a-b114-44d6c27fff23.jpeg" style="height: 9em;" />
    <img src="https://md.globenet.org/uploads/ce241c85-4275-4ab0-9142-c52d1e8723f4.png" style="height: 9em; padding-left: 1em;" />
</center>

Sterilized reappropriation by economic actors
- also because "free software" made people think too much of gratis = doesn't exactly encourage customers to pay
- but the root confusion between sources "available" vs sources "open to contribution"
- open-washing: it's trendy, it sounds ethical without sticking your neck out

<br/>
<br/>

<center>

Legally: **no difference between free software and open source**

Philosophically: Free = Open source + ✨ Values ✨ <span style="color: red; font-weight: bold;">(= ??? but which ones ???)</span>

An AGPL-licensed project that promotes reactionary Catholic ideas — is it free or not?
</center>

---

## The impossible business model?

<center>
 <img src="https://md.globenet.org/uploads/40b2dca0-e7ed-40cc-abd5-8f60deaa1993.png" style="height: 9em;" />
</center>

- **Paid features** ("open core"): non-free stuff → furrowed brows from the free software crowd

- **Selling services**: "the big ones pay" for support or development, but only applicable to some projects

- **Patronage/sponsorship**: loss of independence

- **Donations / grants**: takes a lot of energy, "project" logic when most of the work is maintenance

- **Self-exploitation** (a.k.a volunteering): applicable to small projects, ticking time bomb
   - [tons of software is maintained by a handful of people, sometimes a single person, sometimes *zero*](https://framatube.org/w/8uNwWJqPe4yKqnYKibD6JB?start=10m55s)
   - [**`xz-utils`**, disaster barely averted](https://www.youtube.com/watch?v=aoag03mSuXQ) -> one lone dev, drowning and harassed by issues
   - [**`python-requests`**, or free software as a trap-springboard for a bipolar person](https://kennethreitz.org/essays/2026-03-18-open_source_gave_me_everything_until_i_had_nothing_left_to_give)

---

## Free software everywhere, GAFAM everywhere

<div style="display: flex;">
<div style="width: 75%; margin: auto;">
   <img src="https://md.globenet.org/uploads/ab824220-e553-4983-ad9a-f2f7c87f7251.png" width="100%"/>
</div>
<div>
    <br/><br/>
    <div><strong>Different typologies</strong></div>
        <ul>
    <li>"mainstream" / well-known software</li>
    <li>niche software</li>
    <li>operating systems (linux distros)</li>
    <li>building blocks (libraries)</li>
    <li>programming languages</li>
    <li>formats, protocols</li>
</ul>
<br/>
<br/>
<strong>The GAFAM also use free software</strong>

You could almost say their empire <br/>was built *thanks to* free software ...
</div>
</div>

---

## 2007: the turning point

- First smartphones, Android developed by Google (free/open source, based on Linux!)
- Rise of Facebook, online platforms, the "cloud", <strong style="text-decoration-line: underline; text-decoration-thickness: 5px;">thanks to free/open source</strong>

<br/>
<br/>

<center>
→ <strong>emergence of surveillance capitalism, GAFAM hegemony, ...</strong>
<br/><br/>
<img src="https://md.globenet.org/uploads/78562462-889a-4ca6-a233-7dd4fdb1ebb4.jpeg" style="height: 12em;" />
<img src="https://md.globenet.org/uploads/60f8601f-9684-449b-9d03-fea8eef727c7.jpeg" style="height: 12em;" />
<img src="https://md.globenet.org/uploads/916a090d-5c1b-4e19-ab4e-f992129227f2.png" style="height: 12em;" />
<br/><br/>
→ The "rules of the game" change: <strong>fewer and fewer programs run "on our machines"</strong>
<br/>
→ <strong>Does it even matter whether they are free or not? How much can we trust third parties ... <br/>Who runs the services? What happens to the data, etc ...</strong>
</center>

---

## 2014: even Microsoft ends up playing nice

<center>
<img src="https://md.globenet.org/uploads/8cec61aa-0462-4695-86ac-9f9171c5ce0f.png" style="height: 20em;" />

<img src="https://md.globenet.org/uploads/8b110815-1fc3-4667-a611-970415a7205f.jpeg" style="height: 20em;" />

<br/>

→ <strong style="padding-top: 1em; text-decoration-line: underline; text-decoration-thickness: 5px;">Free software is no longer a threat, it is a resource for capital, it is the <em>status quo</em></strong>
</center>



---

## 202x: free software keeps being engulfed by the GAFAM

- **Google, sponsor number 1 of FOSDEM** (the biggest Free/Open Source conference in Europe)

<center>
    <img src="https://md.globenet.org/uploads/b67f2da5-dd81-4e0d-859a-7d3c7e792d06.png" style="height: 25em;"  />

<strong>Free software everywhere, digital freedoms nowhere?</strong>
</center>

---

## 202x: free software keeps being engulfed by the GAFAM

- **[Chromium](https://en.wikipedia.org/wiki/Chromium)/Chrome and [Android](https://en.wikipedia.org/wiki/Android) are free software, cornerstones of the Google empire**

<center>
    <img src="https://md.globenet.org/uploads/282e5e32-adf1-4af2-ad7b-2056ef8a9e81.png" style="height: 6em;" />
</center>


- **Firefox is funded [90% by Google](https://en.wikipedia.org/wiki/Firefox#Google)**
    - ?!?!?
    - A "free" piece of software? Are Mozilla devs "free" to code any feature they want?
    - Yet a huge stake in terms of the evolution of the rules/how the web works

- **Amazon abusing MongoDB without giving anything back** ([1](https://techcrunch.com/2019-01-09/aws-gives-open-source-the-middle-finger/), [2](https://mjtsai.com/blog/2019-01-14/aws-mongodb-and-the-economic-realities-of-open-source/))
    - Money printer for Amazon in the form of SaaS
    - MongoDB and Elasticsearch strike back by creating [the SSPL license](https://en.wikipedia.org/wiki/Server_Side_Public_License) (Server-Side Public License, a kind of hardcore AGPL)
    - ... not considered free
    - → checkmate, **either big capital exploits "the commons", or you restrict usage (freedom 0) = That'sNotFree™**

- **Microsoft trains its AI on code repositories hosted on GitHub** ...

---

## Dogmatic bogging-down: the CHATONS charter episode


<center>
<img src="https://md.globenet.org/uploads/81f85f68-3b2a-4d9a-a66e-d155f0b1a882.png"  style="height: 15em;" />
    <div style="width: 150px; display: inline-block;"> </div>
<img src="https://md.globenet.org/uploads/2ff7e9b9-1c09-4485-b2eb-dd98a03526a2.png" style="height: 15em;" />
</center>

<center style="padding-top: 0.5em;"><strong>
    Grey area: recreating interoperability may require <span style="text-decoration-line: underline; text-decoration-thickness: 5px;"> proprietary building blocks</span> !! ... ??
</strong></center>

**Schism**
- **Dogmatic purist free-software-ism**: <strong>\*100%\*</strong> free and that's it, even at the cost of excluding use cases, legitimate situations, collectives ...
- **Emancipatory computing**: free software is not sufficient, (nor necessary?), to be balanced with pragmatism and purpose, a broader approach ...

<center style="padding-top: 0.5em;"><strong>
→ 3~6 months of volunteer energy swallowed up, the CHATONS collective labeled "proprietary", it took insane proportions ...
</strong></center>

---

## Free software: an obsolete struggle

- Free software was invented **40 years ago**
- Not really questioned or evolved since, despite the mayhem of the last 20 years

<br/>
<br/>
<center style="font-size: 1.2em;">
    <strong>In reality, <span style="text-decoration-line: underline; text-decoration-thickness: 5px;">if tomorrow Facebook's or Twitter's code were published under a free license</span></strong><br/>
    <strong><span style="text-decoration-line: underline; text-decoration-thickness: 5px;">it would change basically nothing about the societal stakes</span></strong>
</center>
<br/>

- **Governance**: it is Facebook / Twitter who decides how its code / the "rules of the game" evolve.
    - Send a PR if you want, it won't be merged
- **Network effect**: you can fork / start your own Facebook if you want, nobody will be on it
- **Centralization, monetization of private life, generalized surveillance**: if it's centralized and keeps growing, it will end up corrupted by money and power
- **Impunity**: open code or not, we know the GAFAM are not in danger despite all the disgusting scandals
- ...

<br/>
<br/>
<center style="font-size: 1.2em;">
   <strong style="text-decoration-line: underline; text-decoration-thickness: 5px;">Chrome(ium) and Android are free, that doesn't take any power away from Google, quite the opposite</strong><br/>
    <strong>Some free tools / building blocks come from Meta or Twitter: Bootstrap, React, Docusaurus, ...</strong>
<br/>
</center>


---

<br/>
<center>
    <h2>"Free Software, Free Society", really dude?</h2>
</center>


<div style="width: 80%; margin: auto; border-left: 10px solid lightgrey; padding-left: 10px; ">
    <em>
Deleting unemployed people's benefits with emails sent on Thunderbird, refusing someone's medical treatment with a LibreOffice Calc spreadsheet, changes nothing for the better.

That our racist police kills without due process and then files its report under Linux won't make it less racist.

Video surveillance won't make my life sweeter if I know everything is stored on a self-hosted server and watched on VLC installed on Manjaro.

In a society that is racist, capitalist, sexist and reactionary on every front, everything stays rotten and bitter, even if there's a Tux on the wallpaper. Would Elon Musk seem friendlier if he were a fervent admirer of GPL licenses? What about <a href="https://www.portail-ie.fr/univers/blockchain-data-et-ia/2024/grok-1-lia-open-source-delon-musk-alimentee-par-x/">his Open Source AI</a>?
    </em>
</div>

<center>
(copy-pasta from <a href="https://blog.cyphergoat.net/blog/a-quoi-servent-les-libristes/">À quoi servent les libristes -- Cyphergoat.net</a>, itself translated from French)
</center>

<br/>

<center>
<em>"Yeah no but that's because free software is <strong>neutral,</strong><br/>
    you can't restrict usage, it's a slippery slope!"</em>

→ OK dude, personally I don't feel like staying neutral while the jackboots march.
**In a year the far-right could be in power and you ... install Coreboot and organize TupperVim meetups?**
</center>


---

<center>
    <h2>The imposture of free software</h2>
</center>

<center>
<img src="https://md.globenet.org/uploads/b20395a9-9723-42d6-bbd5-46fb9b445c90.gif" style="height: 12em;"  />
    <div style="width: 50px; display: inline-block;"></div>
<img src="https://md.globenet.org/uploads/455ba080-8fb3-427f-85bc-6126cb80062e.png" style="height: 12em;" />
<br/>
<img src="https://md.globenet.org/uploads/90bac76c-6400-4a6d-9214-e97429744130.jpg" style="height: 10em;"/>
<img src="https://md.globenet.org/uploads/f1146fb2-bff0-46b2-b20b-c759906f1429.jpg" style="height: 10em;" />
<br/>

<strong>More like "Free Software, Free Silicon Valley Engineers", am I right?</strong>

</center>

---

<center>
    <h2>Free software is an obsolete struggle,</br>
    and yet it hides the forest of digital emancipation</h2>


 <img src="https://md.globenet.org/uploads/6ea6e724-84bd-4dd7-8ea4-614feba6c345.png" style="height: 25em;" />
</center>

---

<center>
    <h1 style="font-size: 3em; width: 75%; margin-top: 2.5em;">What are we<br/>really<br/><span style="text-decoration-line: underline; text-decoration-thickness: 10px;">defending</span>?</h1>
</center>

---

## What are we really defending?

<br/>
<center>
<strong>If free software is just one facet of a broader struggle,
    <br/>
    how do we define it?</strong>
</center>
<br/><br/>

<div style="display: flex;" >
    <div style="width: 50%; padding: 0 70px;">
        <ul>
            <li>Decentralization of the internet</li>
            <li>End-to-end encryption</li>
            <li>Respect for privacy</li>
            <li>Horizontal governance</li>
            <li>Non-profit ISPs</li>
            <li>Calling out the techno-police, PRISM/5EYES ...</li>
            <li>Interoperability</li>
            <li>Transparency of technology</li>
            <li>Accessibility, inclusivity</li>
            <li>Technological sobriety, anti-obsolescence</li>
            <li>Consent</li>
            <li>...</li>
        </ul>
    </div>
    <div style="width: 40%; border-left: 10px solid darkgrey; text-align: center;">
        <br/>
        <br/>
        <br/>
        <strong>→ What is the common denominator?</strong>
    </div>
</div>

---

## What are we really defending?

<br/>
<center>
<strong>If free software is just one facet of a broader struggle,
    <br/>
    how do we define it?</strong>
</center>
<br/><br/>

<div style="display: flex;" >
    <div style="width: 50%; padding: 0 70px;">
        <ul>
            <li>Decentralization of the internet</li>
            <li>End-to-end encryption</li>
            <li>Respect for privacy</li>
            <li>Horizontal governance</li>
            <li>Non-profit ISPs</li>
            <li>Calling out the techno-police, PRISM/5EYES ...</li>
            <li>Interoperability</li>
            <li>Transparency of technology</li>
            <li>Accessibility, inclusivity</li>
            <li>Technological sobriety, anti-obsolescence</li>
            <li>Consent</li>
            <li>...</li>
        </ul>
    </div>
    <div style="width: 40%; border-left: 10px solid darkgrey; text-align: center;">
        <br/>
        <br/>
        <br/>
        <strong>→ What is the common denominator?
        <br/><br/>
        Fighting the power relations
        <br/>
        carried by technology / tools
        <br/>
        <br/>
        Emancipation,<br/>horizontality, self-determination</strong>
    </div>
</div>

<br/>
<center>
    <strong>Well well, that suspiciously resembles the definition of "libertarian (anarchist)" or "anarchism"</strong>
</center>


---

## Cyber-anarchism

(No, anarchism is not chaos, and it's not planting bombs in the metro, thanks CNews and BFMTV...)

Wikipedia:
<div style="padding-left: 15px; border-left: 15px solid grey; width: 85%; margin: auto;">
    The <strong>libertarian</strong> or <strong>anarchist</strong> project aims to build <strong>a society without domination or exploitation, where producer-individuals freely associate and cooperate through dynamics of self-management, federalism and political liberty</strong> via direct democracy organized around imperative mandates.
</div>

Applied to computing, to the digital, to technology, this gives:
<center>

(Tele-communism? techno-libertarianism?)

<h4>
    cyber-anarchism, or even ✨ cyber-LGBTQIACABnarchism ✨
</h4>


<img src="https://md.globenet.org/uploads/ed91a340-cdbd-4c59-9b7a-7c4f1114ab22.jpg" style="height: 8em;" />
<span style="width: 50px; display: inline-block;"></span>
<img src="https://md.globenet.org/uploads/b1fd12ad-0801-4523-b51e-f6a7a6461d5c.jpg" style="height: 8em;" />

<h5>
Critiquing the power relations carried by technology / tools,<br/>
reappropriation, emancipation, building tools through horizontal dynamics...
</h5>


</center>


---

<br/>
<br/>
<center style="font-size: 1.2em;">
    <h2>
        Step 1
    </h2>
<strong>Rename JDLL (Libre Software Days) to</strong>
<br/>

✨ Days of Technological Emancipation and Anarcho-Libertarian Computing ✨

<h3>(DTEALC)</h3>


or alternatively

✨ Congress of Internet Anarchists ✨

<h3>(CIA)</h3>


or alternatively

✨ Congress of Non-Interfering Liberties ✨

<h3>(CNIL — as in the French data protection authority)</h3>

</center>

---

## Converging with other struggles

## There are a thousand things to learn from other comrades

- How to create inclusive spaces (IRL or online)
- Popular education techniques
- Methods for welcoming, facilitating, organizing communities, collective intelligence
- Knowing how to care for collectives
- Knowing how to communicate with the public
- Ecological stakes
- Political theories
- Understanding what people actually need in terms of tools or features, on the ground
- Understanding why existing tools don't meet those needs
- ...

<center>
See also: <a href="http://www.cooperations.infini.fr/spip.php?article11428">Beyond working in silos: the "tragedy of LSD" — Free, Solidary, Sustainable (Libre, Solidaire, Durable)</a>
<br/>
<img src="https://md.globenet.org/uploads/58fbfd3b-1513-45f3-95ec-33a92d6205f0.jpeg" style="height: 9em;" />
</center>

---

## Fuck techno-solutionist contempt

Digital emancipation is **a systemic question**, far beyond purely "software" or "technical" aspects ...

- *"People are stupid for using WhatsApp when Signal exists"*
  - Well actually, leaving WhatsApp can mean cutting yourself off from your family. Does cutting yourself off from your family make you free?

<br/>

- *"LOL you use Google/Windows/a Mac, that's bad"*
  - Well actually, if leaving a hegemony were easy, the problem wouldn't exist

<center style="padding: 30px 0;">
<img src="https://md.globenet.org/uploads/403497b8-caa4-48a9-9051-e1c13d1c6f56.jpg" style="height: 12em;"/>
</center>

<center>
<strong>
We won't emancipate anyone with heavy-handed, guilt-tripping techno-solutionist injunctions.

It's just a way of burying your head in the sand about a whole part of the problem, while placing yourself above others.
</strong>
</center>

---

## Struggling is collective

<center>
<img src="https://md.globenet.org/uploads/3c82c63c-fa6a-4539-badb-bf757d19054c.png" style="height: 2em;" />
</center>

- "I self-host my email"
    - Great, but if the rest of society uses GMail, Google will still have your emails

- "Just do the same, you only have to use Docker, it's easy"
    - Actually, no, it's not easy, you're just a white self-taught engineer guy who bathes in computing

- "The government censors, but I know how to use a VPN and change my DNS"
    - Good for you, what about the remaining 99.99% of the population?

<br/><br/>

<center><strong>
If only you and your engineer buddies know how to emancipate yourselves,<br/>
that's not emancipation,<br/>
that's just techno-wanking among the privileged
</strong></center>


---

## Check your privileges

Typical profile of a free-software zealot: young, able-bodied, white cisgender straight man, master's degree / self-taught, born in the West

<center>
<strong>→ How subversive do you think you can be, building an emancipatory alt-tech,<br/>when you yourself are in the top 0.1% of the privileged at a global scale?</strong>
</center>

<br/>

- [5-10%](https://arxiv.org/pdf/2105.08777) women in free software (~1% in Debian), vs [~20%](https://rootstack.com/en/blog/women-tech-2024-increasing-their-presence-development-world) in computing in general
- LinuxFR working itself into a frenzy at the slightest inclusive midpoint dot, with sudden empathy for dyslexic people
- 32 free-software zealots coming out of the woodwork as soon as someone mentions a non-mixed / chosen-mix event
    - e.g. LUGate @ Strasbourg: reaction on the LUG mailing list to the Cybercabanes workshop by Hackstub/Hacqueen in 2022
- Testimonies in bulk from people who don't feel legitimate, or about the effort it takes to fit into such an environment
- *"Oh no there's a trans flag in my interface, yet technology should stay neuuuuuutral"*

<center>
<img src="https://md.globenet.org/uploads/845a5f4e-1527-4381-83ce-fada33d93568.png" style="height: 7em;" />
<img src="https://md.globenet.org/uploads/0eab6ac4-5945-4ebb-b61a-554c89b2c61f.jpg" style="height: 7em;" />

Apparently, "displaying a trans flag on March 31st" = "pushing a political ideology" (help) 🤦
</center>

---

## Check your privileges

Typical profile of a free-software zealot: young, able-bodied, white cisgender straight man, master's degree / self-taught, born in the West

<center>
<strong>→ How subversive do you think you can be, building an emancipatory alt-tech,<br/>when you yourself are in the top 0.1% of the privileged at a global scale?</strong>
</center>

<br/>

- [5-10%](https://arxiv.org/pdf/2105.08777) women in free software (~1% in Debian), vs [~20%](https://rootstack.com/en/blog/women-tech-2024-increasing-their-presence-development-world) in computing in general
- LinuxFR working itself into a frenzy at the slightest inclusive midpoint dot, with sudden empathy for dyslexic people
- 32 free-software zealots coming out of the woodwork as soon as someone mentions a non-mixed / chosen-mix event
    - e.g. LUGate @ Strasbourg: reaction on the LUG mailing list to the Cybercabanes workshop by Hackstub/Hacqueen in 2022
- Testimonies in bulk from people who don't feel legitimate, or about the effort it takes to fit into such an environment
- *"Oh no there's a trans flag in my interface, yet technology should stay neuuuuuutral"*

<center>
<img src="https://md.globenet.org/uploads/845a5f4e-1527-4381-83ce-fada33d93568.png" style="height: 7em;" />
<img src="https://md.globenet.org/uploads/0eab6ac4-5945-4ebb-b61a-554c89b2c61f.jpg" style="height: 7em;" />

Apparently, "displaying a trans flag on March 31st" = "pushing a political ideology" (help) 🤦
</center>


<img src="https://md.globenet.org/uploads/98221104-d600-4968-ab23-a99e818c9e89.gif" style="position: absolute; bottom: 3em; left: 35em; height: 9em;" />
<img src="https://md.globenet.org/uploads/d01542b9-c799-4729-b4f5-9344b31bc047.png" style="position: absolute; transform: rotate(-20deg); bottom: 10em; left: 9em; width: 40em;" />



---

<center  style="padding-top: 2em;">
<img src="https://md.globenet.org/uploads/e821f2a0-7ff9-4e9d-aa52-ecaaec4a6741.jpeg" style="height: 25em;" />
</center>

---

## Ecology, well, that's a subject too


<center style="padding-top: 3em;">
<img src="https://md.globenet.org/uploads/07f8115e-ab19-47cd-8b38-f31076c5f9f5.png" style="height: 17em;" />
<span style="display: inline-block; width: 100px;"></span>
<img src="https://md.globenet.org/uploads/90ef0c11-4c90-4d2d-b3b0-07879dd421bd.png" style="height: 17em;" />
</center>
<div style="padding-left: 350px;"><small>(visual idea <a href="https://louisderrac.com/conferences/libre-acceptable/">stolen from Louis Derrac</a>)</small></div>

<center style="font-weight: bold; padding-top: 1em;">
    → All of this has concrete implications in terms of hardware people buy, hence manufactured, hence mined
    <br/>
    and in terms of "who in the world can actually use this software"
</center>


---


## Free software as technocracy / do-ocracy


<center>
    <img src="https://md.globenet.org/uploads/c32d9f49-5292-447a-acc7-f05000796181.png" style="height: 25em;" />
</center>

---

## Free software as technocracy / do-ocracy


<center>
    <img src="https://md.globenet.org/uploads/48a2df53-1e9f-4d18-b4dd-572656788056.png" style="height: 25em;" />
</center>

---

## "Just contribute", "Just send a PR"

<center>
    <img src="https://md.globenet.org/uploads/6088c97d-3653-42f4-81f9-ad5b6f9197bc.jpg" style="height: 25em;" />
</center>

---

## Firefox Ideas

<center>
    <img src="https://md.globenet.org/uploads/0872871a-39f1-4cec-af16-695d379b5206.png" style="height: 25em;"/>
</center>

---

## Free software as technocracy / do-ocracy

<center>

<div width="100%" style="padding-top: 3em;">
The 4 freedoms of free software (as a developer with time and energy):
</div>

<div>
<ol start="0" width="100%">
    <li>use</li>
    <li>study</li>
    <li>redistribute</li>
    <li>improve</li>
</ol>
</div>

---

## Free software as technocracy / do-ocracy

<center>

<div width="100%" style="padding-top: 3em;">
    The 4 freedoms of free software <strong>as a user</strong>:
</div>

<div>
<ol start="0" width="100%">
    <li style="font-weight: bold;">use</li>
    <li style="text-decoration: line-through;">study</li>
    <li style="text-decoration: line-through;">redistribute</li>
    <li style="text-decoration: line-through;">improve</li>
</ol>
</div>

<div style="padding-top: 3em;">
(Fun fact: the earliest definitions of free software didn't even include freedom 0 ...)

<br/>

<strong >
As a foundation for emancipation, we've seen better...
</strong>
</div>

</center>

---

## Free software as technocracy / do-ocracy

<div style="margin: auto; width: 65%; padding-top: 4em;">
<strong>Technocracy</strong>: A form of governance that consists of giving <strong>power to those with technical skills</strong>
<br/>
<br/>
<br/>
<strong>Do-ocracy</strong>: An organization in which individuals have <strong>power in proportion to what they do</strong>, the tasks they choose and execute autonomously.
</div>

<center style="padding-top: 2em;">
Forms of organization / governance that have their advantages ... and also their limits.

<strong>Especially when those who are impacted cannot necessarily "do"...</strong>

That looks an awful lot like domination through a tool ...
</center>

---

## Deconstructing techno-elite culture

The free-software crowd:
- *"Just contribute"*
- *"For people to emancipate themselves, they need to know how to code, use the command line etc."*
- *"`Docker` is easy"* <small>(well no, actually not)</small>
- *"You should really use BSDFromScratch with NixPkgs on a Hurd kernel, that's what I use for my website's Kubernetes cluster"*

<br/>

But it goes further, <strong style="text-decoration-line: underline; text-decoration-thickness: 3px;">the users themselves have internalized the elitism</strong>:
- *"I'm useless at computing"*
- *"I'm a noob, I use the graphical interface instead of the command line"*
- "The tool must be right" (Anecdote about Valérie from accounting at Coopaname: *"It tells me I'm not allowed, so I must not be allowed"* <small>Spoiler: actually, she should have been allowed</small>)

<br/><br/>
<center>
Generally speaking, <strong>computing is experienced as magic</strong>

and above all, <strong style="text-decoration-line: underline; text-decoration-thickness: 3px;">people declare themselves non-experts</strong> (even flagellate themselves), <strong style="text-decoration-line: underline; text-decoration-thickness: 3px;">therefore not legitimate to criticize / question the tool</strong>
</center>

---

## Being a proletarian vs being a craftsperson

Computing tools are **means of production**

They define **certain rules of society** (e.g. social platforms)

or **how you do your job** (e.g. accounting software) (see also [*Code is law* -- Lawrence Lessig](https://framablog.org/2010-05-22/code-is-law-lessig/))

**The tool conditions the way we use it, work, and think**

- Having only the right to use the tool, without the legitimacy to criticize it, <strong style="text-decoration-line: underline; text-decoration-thickness: 3px;">that is being a proletarian of computing</strong>
- It is accepting to adapt to a tool that is not adapted
- It is accepting the suffering caused by the tool
- It is denying the expertise you have about usage and need


<div style="width: 75%; text-align: center; margin: auto; padding-top: 2em;">
The first people who know how a tool should work<br/>
are the people who use it.
<br/>
    <br/>
<strong>
    To emancipate yourself is to have power over your tool: <span style="text-decoration-line: underline; text-decoration-thickness: 3px;" >being a craftsperson</span>,<br/>
    understanding how it works,<br/>
    and knowing how to say how it should work
</strong>
</div>

---

<br/>
<br/>
<center style="font-size: 1.2em;">
    <h2>
        Step 1
    </h2>
<h3>Fuck techno-elitism</h3>
<br/>

This is my tool of work

I know how I use it, I have the right to know how it works

<strong>I'm not a dev, but <span style="text-decoration-line: underline; text-decoration-thickness: 3px;" >I have the right to take a critical look at my tool</span></strong>

<strong>I'm not a dev, but <span style="text-decoration-line: underline; text-decoration-thickness: 3px;" >I am legitimate to say how I think it should work</span></strong>

<strong>I'm not a dev, but <span style="text-decoration-line: underline; text-decoration-thickness: 3px;" >I have the right to expect my opinion to be taken into account</span></strong>

It's not up to humans to adapt to the tool

It's up to the tool to be adapted to humans
</center>

---

## Making society: power to the users

- Believing people will emancipate themselves by turning them into developers is a liberal, individualist, completely delusional vision
- Emancipation is collective, it requires **working together, making society**
- **Users should have power over the tool, through the developers**
- Developers cannot be volunteers trading their free time for power
- **Break the boundaries: devs and users should be colleagues, friends, comrades in struggle**


<center>
<img src="https://md.globenet.org/uploads/296fd933-3bb2-4643-8598-d07427be633e.png" style="height: 17em;" />
</center>

- A whole culture to invent. A good vibe in project-communities like [YesWiki](https://yeswiki.net/), [TiBillet](https://tibillet.coop/)
- (For all this to happen, users still need to feel legitimate, and devs need to be proactive...)


---

## Stop sacralizing technology, start sacralizing humans

*"A system is the reflection of the structure of the collective that designed it."* ([Conway's law](https://en.wikipedia.org/wiki/Conway%27s_law))

<br/>
<center>
Current dev platforms are <strong>centered on the technical</strong>:<br/>
the code, the issues, the PRs, the pipelines

<br/>

What about platforms centered on
<strong>use cases, needs, feedback and experience, design, making decisions collectively, ... ?</strong>
</center>
<br/>

(A whole culture to invent...)

Stop burying your head in the sand about the business model
- The biggest cost of a project is not its development, it is the invisible work of maintenance
    - (hmm, doesn't that somehow echo feminist struggles?)
- To hell with "project" logic
- Some tools are so essential they should be funded like a public service
- ...
- (But can any of this exist in a capitalist and neo-liberal world?)

---

## Conclusion

<center>
<img src="https://md.globenet.org/uploads/86ae9535-a8c0-4def-b45f-e6dc32fd468d.png" style="height: 2.5em;" />
</center>

**Free software was born 40 years ago. It is politically obsolete. For at least 10-15 years.** (Hello?)

**Free software: the digital social-democracy (social-technocracy)?**
- Not supposed to be an end in itself, just a stepping stone towards "real commons"
- By accepting too much to be buddy-buddy with or engulfed by capital / the GAFAM, it has no political or emancipatory substance left
- Dominated by white cis straight men, many of them off the mark on gender, anti-ableism, inclusivity... "Technology is neutral" (help)
- The blinders of sterile activist purity prevent progress <small>(... cf. SSPL, the schism around the CHATONS charter, post-free licenses, ...)</small>

<br/>

**It is high time to find another anchor (a charter? ..) for an "ethical", "convivial", "caring", inclusive, eco-friendly, acceptable, kind, emancipatory, libertarian (anarchist) alt-tech ...**
- transparent, horizontal, *collective* governance, ***with*** the users
- respect for all impacted humans
- accessible, internationalized, ...
- sustainable, reasonable use of resources
- no deceptive interfaces or other toxic features
- ...

**Money? 👏👏👏🎵 There is some! 👏👏👏🎶 But it is all earmarked for AI! 👏👏👏🎵**



---

<div style="display: flex; margin: 0.5em auto; width: 75%;">
    <img src="https://md.globenet.org/uploads/2e3113ec-a195-4cc8-a0c5-90aeacf35257.png"  style="height: 6em;" />
    <div style="display: inline-block; flex-grow: 1;"></div>
    <img src="https://md.globenet.org/uploads/fb49da48-482d-4bd3-a022-844b748c512a.png" style="height: 6em;" />
</div>

<center>
<img src="https://md.globenet.org/uploads/2cfaac48-5f42-4a0f-9b53-3bfd1a08cb9d.png" style="height: 12em;" />

<h4>Slides URL: <a href="https://link.infini.fr/imposture">link.infini.fr/imposture</a></h4>
</center>

<div style="display: flex; margin: 0.5em auto; width: 75%;">
    <img src="https://md.globenet.org/uploads/ed91a340-cdbd-4c59-9b7a-7c4f1114ab22.jpg" style="height: 6.5em;" />
    <div style="display: inline-block; flex-grow: 1;"></div>
    <img src="https://md.globenet.org/uploads/b1fd12ad-0801-4523-b51e-f6a7a6461d5c.jpg" style="height: 6.5em;" />
</div>

---

## References (1/2)

- [American combat drones switch to Linux](https://linuxfr.org/news/les-drones-de-combat-americains-basculent-sous-linux)
- [FOSS Dystopia](https://idiomdrottning.org/foss-dystopia)
- [Conférence gesticulée: Informatique ou libertés ? (Computing or freedoms?)](https://informatique-ou-libertes.fr/)
- [Are digital commons doomed to become "commons of capital"?](https://scinfolex.com/2018-06-24/les-communs-numeriques-sont-il-condamnes-a-devenir-des-communs-du-capital/)
- [Can you do free software without a political vision?](https://www.canalc2.tv/video/15197)
- [Low tech: reappropriating technology in the face of digital-everything](https://www.ritimo.org/Low-tech-face-au-tout-numerique-se-reapproprier-les-technologies-8264)
- [No sexism among free-software people?](https://framablog.org/2013-05-24/pas-de-sexisme-chez-les-libristes/)
- [On FOSSbros](https://adrian.geek.nz/fossbros)
- [What are free-software zealots good for?](https://blog.cyphergoat.net/blog/a-quoi-servent-les-libristes/)
- [Free software and anarchism](https://framablog.org/2023-10-09/logiciel-libre-et-anarchisme/)
- [The Telekommunist Manifesto](https://media.telekommunisten.net/manifesto.pdf)
- [Free software: simple, basic](https://bzg.fr/le-logiciel-libre-simple-basique/)
- [CHATONS forum - Should there be exceptions to the 100% free clause?](https://forum.chatons.org/t/faut-il-des-exceptions-pour-la-clause-100-libre/5015) and also [this one](https://forum.chatons.org/t/que-vous-soyez-dans-le-brouillard-ou-profondement-contre-le-texte-au-vote/5162) and also [this pad](https://pad.sans-nuage.fr/p/whishlist-exceptions)
- [Report of the open forum "Should we be done with Free (software)?"](https://dérivation.fr/compte-rendu-du-forum-ouvert-faut-il-en-finir-avec-le-libre/)
- [Technofeminism - How digital aggravates inequalities (Technoféminisme)](https://www.grasset.fr/livre/technofeminisme-9782246828822/)

---

## References (2/2)

- [Beyond working in silos: the "tragedy of LSD", Free, Solidary, Sustainable](http://www.cooperations.infini.fr/spip.php?article11428)
- [Convivial tools (Outil convivial)](https://en.wikipedia.org/wiki/Tools_for_Conviviality)
- [A Cyborg Manifesto](https://en.wikipedia.org/wiki/A_Cyborg_Manifesto)
- [Post Open-Source](https://www.boringcactus.com/2020-08-13/post-open-source.html)
- [Copyfarleft](https://wiki.p2pfoundation.net/Copyfarleft)
- [Anti-Capitalist Software License](https://anticapitalist.software/)
- [The exploitation paradox in open source](https://lwn.net/Articles/1058031/)
- [For an acceptable digital in the general interest (Pour un numérique acceptable et d'intérêt général)](https://techologie.net/episodes/80-pour-un-numerique-acceptable-et-dinteret-general/)
- [The acceptable digital (Le numérique acceptable)](https://louisderrac.com/numerique-acceptable/)
- [Towards a convivial design of digital commons (Vers un design convivial des communs numériques)](https://www.conviviel.org/manifeste/)
- [The manifesto of La Spirale](https://spiralecoop.notion.site/Manifeste-de-la-spirale-cc2e27bc71224c4aad049435bc0ee29b)
- [LinkedIn rant about companies that "consume" free software](https://www.linkedin.com/posts/guillaume-ch%C3%A9ramy-%F0%9F%90%A7-01039226_glissade-du-jour-o%C3%B9-coup-de-gueule-activity-7401575872908128258-469k)
- [Are digital commons doomed to become "commons of capital"?](https://scinfolex.com/2018-06-24/les-communs-numeriques-sont-il-condamnes-a-devenir-des-communs-du-capital/)
- [Collectif Designers Éthiques (Ethical Designers collective)](https://designersethiques.org/)
- [Collectif Limites Numériques (Digital Limits collective)](https://limitesnumeriques.fr/)


---

## A few examples of post-free licenses


- [Creative Commons "non-commercial"](https://creativecommons.org/2016-09-09/why-were-fighting-to-protect-noncommercial-uses/)
- [Coopyleft license](https://wiki.coopcycle.org/en:license) → right of use reserved to cooperatives (and individuals)
- [Anti-Capitalist Software License](https://anticapitalist.software/) → right of use, except for capital
- [i'm so tired license](https://olmewe.com/notes/istsl/)
- [Hippocratic License](https://firstdonoharm.dev/) → forbid disgusting stuff: human rights violations, ecocide, worker exploitation, ...
- [Non-Violent License (NPL)](https://thufie.lain.haus/NPL.html) and CNPL
- [Reciprocity licenses](https://scinfolex.com/2014-09-22/comprendre-le-principe-des-licences-a-reciprocite-en-5-minutes/)<br/>
  - [Peer Production License](https://scinfolex.com/2012-11-10/peer-production-licence-une-licence-concue-pour-les-biens-communs/) → commercialization possible only in exchange for a financial contribution
  - CopyFair


General discussion:
- [Post open-source](https://www.boringcactus.com/2020-08-13/post-open-source.html)
- [Copyfarleft](https://wiki.p2pfoundation.net/Copyfarleft)
