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
<em>a.k.a: Is free software liberal — or anarchist?</em>

<em>a.k.a: The free software hiding the forest of digital emancipation</em>

<em>a.k.a: Free software everywhere, freedom nowhere</em>

<em>a.k.a: PS to everyone treating free software as an end in itself —<br/>fucking hell, what are we actually defending, politically?</em>
</p>
</div>

<br/>

<h2 style="color: #333; text-align: center;">Aleks / JDLL 2026</h2>
<h3>Slides URL: <a href="https://link.infini.fr/imposture">link.infini.fr/imposture</a></h3>
</center>

<!-- English translation of the original French slides by Aleks (https://github.com/alexAubin/lImpostureDuLogicielLibre), shared under the same CNPL license. -->

---

## Why this talk

- **Deep exhaustion with a scene centered on free software, and with its total absence of political vision**
    - Already called out for at least 8-10 years, usually with kid gloves
    - e.g. Pyg @ RMLL 2018, *Can you do free software without a political vision?*
    - and plenty of others
- The title is 100% sincere. Expect spice.
- **Shake the consensus coconut tree**: no, free software is not going to revolutionize society
- New take on the "beta" I gave to a non-technical crowd @ Coopaname in October 2023

<br/>
<br/>
<br/>
<br/>

- I'll assume you already know what's at stake
- ... and that you believe (or maybe not?) free software is political at its core
- **To be clear: I'm not saying drop free software — I'm saying we have to go beyond it**

---

## About me

<center>
    <img src="img_en/9ecf9821-a945-4212-8a84-128cfa90f235.png" style="width: 12em;"/>
    <img src="img/246f74ab-55f8-4024-92e3-6d14a46a47f4.png" style="height: 7em;"/>
    <img src="img/3c39b5df-1f5a-4ddf-8bdb-a48ddb29514f.png" style="height: 7em;"/>
    <img src="img/07eaa1fc-589a-48b5-af57-e2e0cf6c1ee9.png" style="height: 7em;"/>
    <img src="img/3cd069c9-8e0a-436c-b5f2-22b999b4e884.png" style="height: 7em;"/>
</center>

- Aleks, he/him
- Cis, white, straight, engineer, thirties
- IT worker at [Coopaname](https://coopaname.coop), a Parisian worker cooperative
- Contributor/maintainer of [YunoHost](https://yunohost.org) (a Linux distro for running your own digital services — easily, in theory)
- Member of [Hackstub](https://hackstub.eu) (hackerspace @ Strasbourg) and [Alsace Réseau Neutre](https://arn-fai.net) / [Sans-nuage](https://)
- I like stickers, memes and opossums
- Self-radicalized politically at 18, watching the Hadopi debates in parliament
- Reformed turbo-free-software nerd




---

## The 4 freedoms


<div style="display: flex; margin: auto; width: 90%;">
    <div>
        <img src="img/bcfccd8e-d976-412a-ad27-9b28d96246e6.png" style="height: 10em; padding-right: 1em;" />
    </div>
    <div>
    <center>
        <img src="img/416db157-1a89-4292-97a4-d40a13244117.png"  style="width: 12em; padding-bottom: 1em;" />
    </center>
    <ol start="0" style="padding-right: 30px;">
        <li>the freedom to <strong>use</strong> the program, for any purpose;</li>
        <li>the freedom to <strong>study</strong> how the program works;</li>
        <li>the freedom to <strong>redistribute</strong> copies of the program;</li>
        <li>the freedom to <strong>improve</strong> the program and distribute those improvements.</li>
    </ol>
    </div>
    <div>
        <img src="img/dcdbbc12-f8f9-49c9-9ce8-8d7b8e96012a.png"  style="height: 10em;" />
    </div>
</div>

<br/>
<br/>

- Born in the 80s-90s, when **if you owned a computer, you \*were\* a developer**
- **A legal hack**: turning intellectual property against itself to grow a sort of "commons"
- In practice it means licenses (GPL, MIT, BSD, Apache, ...) that authors sign up to
- **Binary logic**: respects the 4 freedoms → free → ethical → Good™. Proprietary → Evil™.

<center style="padding-top: 1em;">
    <strong>→ Be honest: do people switch to free software <em>for</em> the 4 freedoms?</strong>
</center>

---

## Free software: pillar of alt-tech (alternumérisme)

<table style="width: 100%; text-align: center;">
<tr>
<td style="width: 50%; text-align: center; border: none;"><strong style="background-color: #ddd; padding: 0.5em;">What people actually come looking for</strong></td>
<td style="width: 50%; text-align: center; border: none;"><strong style="background-color: #ddd; padding: 0.5em;">The intention, the political ambition (?)</strong></td>
</tr>
<tr>
<td style="width: 50%; text-align: center; border: none;">
An alternative to big tech<br/>
Computing that doesn't take the piss —<br/>no update firing just as you shut the laptop down<br/>Free, "gives back control", "ethical", "respectful"...
</td>
<td style="width: 50%; text-align: center; border: none;">
<img src="img/a5dd12e8-86aa-47c7-8412-2cdeed17054a.jpeg" style="height: 9em;" />
<img src="img/d8717aed-c192-4865-a17f-1aacffb73297.jpg" style="height: 9em;" />
<img src="img/574d7dc3-8bfe-4f3b-b7bb-3a819cc04c8b.png" style="height: 7em;" />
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
Nothing in free software guarantees<br/>"ethics" or emancipation
</strong></center>
<ul>
<li>Can't code? Exactly one freedom is yours: #0, use</li>
<li><a href="https://linuxfr.org/news/les-drones-de-combat-americains-basculent-sous-linux">American combat drones running Linux</a>, social control, ... ?</li>
<li>Big tech built <em>on</em> free software</li>
<li>Nothing stops anyone shipping toxic features</li>
<li>Shitty accessibility? (cf <a href="https://cstrobbe.gitlab.io/Liberte0/">collectif Liberté 0</a>)</li>
<li>Self-exploitation, dictator-volunteers</li>
<li>"Don't like it? Contribute or fork"</li>
</ul>
</td>
<td style="width: 50%; text-align: center;"><img src="img/589a3da6-dd33-4a52-a296-b13e7742151b.png" style="height: 13em;" />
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

You can fork <small>(if you have the means)</small> when a vendor goes rogue or goes bust
  - → ~independence
  - → ~longevity

---

## Open source: was "free" already too political?

<center style="padding-top: 1em;">
    <img src="img_en/3ee70359-aea0-497a-b114-44d6c27fff23.jpg" style="height: 9em;" />
    <img src="img/ce241c85-4275-4ab0-9142-c52d1e8723f4.png" style="height: 9em; padding-left: 1em;" />
</center>

Sterilized, then reappropriated by industry
- partly because "free" sounded gratis — terrible for selling to customers
- and there's a real confusion between sources merely "available" and sources "open to contribution"
- open-washing: trendy, sounds ethical, commits to nothing

<br/>
<br/>

<center>

Legally: **no difference between free software and open source**

Philosophically: Free = Open source + ✨ Values ✨ <span style="color: red; font-weight: bold;">(= ??? but which ones ???)</span>

An AGPL project campaigning for reactionary Catholic ideas — free or not?
</center>

---

## The impossible business model?

<center>
 <img src="img_en/40b2dca0-e7ed-40cc-abd5-8f60deaa1993.png" style="height: 9em;" />
</center>

- **Paid features** ("open core"): non-free bits → furrowed brows from purists

- **Selling services**: the big players pay for support or dev — works for some projects, not most

- **Sponsorship**: independence quietly erodes

- **Donations / grants**: exhausting to chase, and grant logic funds "projects" — when most of the work is maintenance

- **Self-exploitation** (a.k.a. volunteering): the default for small projects — a ticking time bomb
   - [huge amounts of software are maintained by a handful of people — sometimes one, sometimes *zero*](https://framatube.org/w/8uNwWJqPe4yKqnYKibD6JB?start=10m55s)
   - [**`xz-utils`**, catastrophe barely averted](https://www.youtube.com/watch?v=aoag03mSuXQ) → one maintainer, drowning, harassed over issues
   - [**`python-requests`**: free software as trapdoor for a bipolar developer](https://kennethreitz.org/essays/2026-03-18-open_source_gave_me_everything_until_i_had_nothing_left_to_give)

---

## Free software everywhere, GAFAM everywhere

<div style="display: flex;">
<div style="width: 75%; margin: auto;">
   <img src="img_en/ab824220-e553-4983-ad9a-f2f7c87f7251.jpg" width="100%"/>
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
<strong>Big tech uses free software too</strong>

You could almost say their empires <br/>were built *on top of* free software ...
</div>
</div>

---

## 2007: the turning point

- First smartphones, Android developed by Google (free/open source, based on Linux!)
- Facebook, platforms, the "cloud" rise — <strong style="text-decoration-line: underline; text-decoration-thickness: 5px;">powered by free/open source</strong>

<br/>
<br/>

<center>
→ <strong>emergence of surveillance capitalism, GAFAM hegemony, ...</strong>
<br/><br/>
<img src="img/78562462-889a-4ca6-a233-7dd4fdb1ebb4.jpeg" style="height: 12em;" />
<img src="img/60f8601f-9684-449b-9d03-fea8eef727c7.jpeg" style="height: 12em;" />
<img src="img/916a090d-5c1b-4e19-ab4e-f992129227f2.png" style="height: 12em;" />
<br/><br/>
→ The rules of the game change: <strong>fewer and fewer programs run on <em>our</em> machines</strong>
<br/>
→ <strong>Does "free" even matter anymore? How far can we trust third parties?<br/>Who runs the service? What happens to our data?</strong>
</center>

---

## 2014: even Microsoft ends up playing nice

<center>
<img src="img/8cec61aa-0462-4695-86ac-9f9171c5ce0f.png" style="height: 20em;" />

<img src="img/8b110815-1fc3-4667-a611-970415a7205f.jpeg" style="height: 20em;" />

<br/>

→ <strong style="padding-top: 1em; text-decoration-line: underline; text-decoration-thickness: 5px;">Free software is no longer a threat, it is a resource for capital, it is the <em>status quo</em></strong>
</center>



---

## 202x: free software keeps being engulfed by the GAFAM

- **Google is FOSDEM's #1 sponsor** (Europe's biggest free/open-source conference)

<center>
    <img src="img/b67f2da5-dd81-4e0d-859a-7d3c7e792d06.png" style="height: 25em;"  />

<strong>Free software everywhere, digital freedoms nowhere?</strong>
</center>

---

## 202x: free software keeps being engulfed by the GAFAM

- **[Chromium](https://en.wikipedia.org/wiki/Chromium)/Chrome and [Android](https://en.wikipedia.org/wiki/Android) are free software — cornerstones of the Google empire**

<center>
    <img src="img_en/282e5e32-adf1-4af2-ad7b-2056ef8a9e81.jpg" style="height: 6em;" />
</center>


- **Firefox is funded [90% by Google](https://en.wikipedia.org/wiki/Firefox#Google)**
    - ?!?!?
    - Free software... really? Are Mozilla's devs "free" to ship whatever they want?
    - And the stakes for where the web goes next are enormous

- **Amazon milking MongoDB without giving anything back** ([1](https://techcrunch.com/2019-01-09/aws-gives-open-source-the-middle-finger/), [2](https://mjtsai.com/blog/2019-01-14/aws-mongodb-and-the-economic-realities-of-open-source/))
    - A money printer for Amazon, sold as SaaS
    - MongoDB and Elasticsearch strike back with [the SSPL license](https://en.wikipedia.org/wiki/Server_Side_Public_License) (Server-Side Public License — hardcore AGPL, basically)
    - ... which is refused the "free" label
    - → checkmate: **either capital exploits the commons, or you restrict use (freedom 0) — and then That'sNotFree™**

- **Microsoft trains its AI on code repositories hosted on GitHub** ...

---

## Dogmatic dead end: the CHATONS charter affair


<center>
<img src="img_en/81f85f68-3b2a-4d9a-a66e-d155f0b1a882.png"  style="height: 15em;" />
    <div style="width: 150px; display: inline-block;"> </div>
<img src="img/2ff7e9b9-1c09-4485-b2eb-dd98a03526a2.png" style="height: 15em;" />
</center>

<center style="padding-top: 0.5em;"><strong>
    Grey area: rebuilding interoperability might require <span style="text-decoration-line: underline; text-decoration-thickness: 5px;">proprietary components</span> !! ... ??
</strong></center>

**Schism**
- **Dogmatic purism**: <strong>\*100%\*</strong> free, full stop — at the cost of excluding real use cases, legitimate needs, whole collectives ...
- **Emancipatory computing**: free software is necessary but not sufficient — weigh pragmatism and purpose inside a broader approach ...

<center style="padding-top: 0.5em;"><strong>
→ 3–6 months of volunteer energy swallowed. The CHATONS collective branded "proprietary". It spiraled absurdly ...
</strong></center>

---

## Free software: an obsolete struggle

- Free software was invented **40 years ago**
- Hardly questioned or updated since — through 20 years of chaos

<br/>
<br/>
<center style="font-size: 1.2em;">
    <strong>In fact, if Facebook's or Twitter's code went free tomorrow,<br/>
    <span style="text-decoration-line: underline; text-decoration-thickness: 5px;">it would change essentially nothing</span> about the societal stakes</strong>
</center>
<br/>

- **Governance**: Facebook / Twitter decide how the code — the "rules of the game" — evolve.
    - Send a PR if you want. It won't get merged
- **Network effect**: fork and launch your own Facebook if you want. Nobody will show up
- **Centralization, monetized private life, total surveillance**: anything centralized that keeps growing ends up corrupted by money and power
- **Impunity**: open code or not, Big Tech is untouchable despite every disgusting scandal
- ...

<br/>
<br/>
<center style="font-size: 1.2em;">
   <strong style="text-decoration-line: underline; text-decoration-thickness: 5px;">Chrome(ium) and Android are free — and Google holds more power than ever</strong><br/>
    <strong>Plenty of beloved free tools ship from Meta or Twitter: Bootstrap, React, Docusaurus, ...</strong>
<br/>
</center>


---

<br/>
<center>
    <h2>"Free Software, Free Society", really dude?</h2>
</center>


<div style="width: 80%; margin: auto; border-left: 10px solid lightgrey; padding-left: 10px; ">
    <em>
Cutting the unemployed's benefits by email from Thunderbird, refusing someone's medical treatment from a LibreOffice Calc sheet — nothing about it improves.

Our racist police kills without due process, then files its report under Linux. It is no less racist.

Video surveillance won't make life sweeter because the footage sits on a self-hosted server, watched on VLC on Manjaro.

In a racist, capitalist, sexist, reactionary society, everything stays rotten and bitter, Tux wallpaper or not. Would Elon Musk be a better guy if he adored the GPL? Ask <a href="https://www.portail-ie.fr/univers/blockchain-data-et-ia/2024/grok-1-lia-open-source-delon-musk-alimentee-par-x/">his "Open Source" AI</a>.
    </em>
</div>

<center>
(copy-pasta from <a href="https://blog.cyphergoat.net/blog/a-quoi-servent-les-libristes/">"What are free-software people good for?" — cyphergoat.net</a>)
</center>

<br/>

<center>
<em>"Yes, but free software is <strong>neutral</strong> — you can't restrict usage,<br/>
    that's a slippery slope!"</em>

→ Mate, I'm done being neutral while the jackboots march.
**In a year the far-right could hold power, and you? Flash Coreboot and host a TupperVim meetup?**
</center>


---

<center>
    <h2>The imposture of free software</h2>
</center>

<center>
<img src="img/b20395a9-9723-42d6-bbd5-46fb9b445c90.gif" style="height: 12em;"  />
    <div style="width: 50px; display: inline-block;"></div>
<img src="img/455ba080-8fb3-427f-85bc-6126cb80062e.png" style="height: 12em;" />
<br/>
<img src="img/90bac76c-6400-4a6d-9214-e97429744130.jpg" style="height: 10em;"/>
<img src="img_en/f1146fb2-bff0-46b2-b20b-c759906f1429.jpg" style="height: 10em;" />
<br/>

<strong>More like "Free Software, Free Silicon Valley Engineers", innit?</strong>

</center>

---

<center>
    <h2>Free software is an obsolete struggle,</br>
    and yet it hides the forest of digital emancipation</h2>


 <img src="img_en/6ea6e724-84bd-4dd7-8ea4-614feba6c345.jpg" style="height: 25em;" />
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
    <strong>Hang on — that sounds suspiciously like the definition of "anarchism"</strong>
</center>


---

## Cyber-anarchism

(No, anarchism is not chaos, and it's not planting bombs in the metro, thanks CNews and BFMTV...)

Wikipedia:
<div style="padding-left: 15px; border-left: 15px solid grey; width: 85%; margin: auto;">
    The <strong>libertarian</strong> or <strong>anarchist</strong> project aims to build <strong>a society without domination or exploitation, where producer-individuals freely associate and cooperate through dynamics of self-management, federalism and political liberty</strong> via direct democracy organized around imperative mandates.
</div>

Applied to computing and technology, this gives:
<center>

(Tele-communism? techno-libertarianism?)

<h4>
    cyber-anarchism, or even ✨ cyber-LGBTQIACABnarchism ✨
</h4>


<img src="img/ed91a340-cdbd-4c59-9b7a-7c4f1114ab22.jpg" style="height: 8em;" />
<span style="width: 50px; display: inline-block;"></span>
<img src="img/b1fd12ad-0801-4523-b51e-f6a7a6461d5c.jpg" style="height: 8em;" />

<h5>
Critique the power relations baked into technology —<br/>
reappropriate, emancipate, build tools through horizontal dynamics...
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

## A thousand things to learn from comrades in other struggles

- How to create inclusive spaces (IRL or online)
- Popular education techniques
- Methods for welcoming, facilitating, organizing communities, collective intelligence
- How to care for a collective
- How to talk to anyone outside the bubble
- Ecological stakes
- Political theories
- What people genuinely need from tools, on the ground
- Why the tools that exist fail them
- ...

<center>
See also: <a href="http://www.cooperations.infini.fr/spip.php?article11428">Beyond working in silos: the "tragedy of LSD" — Free, Solidary, Sustainable (Libre, Solidaire, Durable)</a>
<br/>
<img src="img_en/58fbfd3b-1513-45f3-95ec-33a92d6205f0.jpg" style="height: 9em;" />
</center>

---

## Fuck techno-solutionist snobbery

Digital emancipation is **a systemic problem** — nothing like a purely "software" or "technical" issue ...

- *"People are stupid for using WhatsApp when Signal exists"*
  - Leaving WhatsApp can mean losing your family. Is exile emancipating?

<br/>

- *"LOL you use Google/Windows/a Mac, that's bad"*
  - If leaving a hegemony were easy, the problem wouldn't exist

<center style="padding: 30px 0;">
<img src="img_en/403497b8-caa4-48a9-9051-e1c13d1c6f56.jpg" style="height: 12em;"/>
</center>

<center>
<strong>
Nobody is emancipated by guilt-tripping techno-solutionist commandments.

It buries your head in the sand on half the problem — from a comfy position of superiority.
</strong>
</center>

---

## Struggling is collective

<center>
<img src="img/3c82c63c-fa6a-4539-badb-bf757d19054c.png" style="height: 2em;" />
</center>

- "I self-host my email"
    - Great, but if the rest of society uses GMail, Google will still have your emails

- "Just do the same, Docker makes it easy"
    - No. It's not easy. You're a white engineer who was potty-trained in a terminal

- "The government censors, but I know VPNs and custom DNS"
    - Good for you. What about the other 99.99%?

<br/><br/>

<center><strong>
If emancipation extends only to you and your engineer friends,<br/>
it isn't emancipation —<br/>
it's techno-wanking among the privileged
</strong></center>


---

## Check your privileges

The typical free-software militant: young, able-bodied, white, cis, straight, master's degree or proudly self-taught, born in the West

<center>
<strong>→ How subversive can you really be, building emancipatory alt-tech<br/>from the global top 0.1% of privilege?</strong>
</center>

<br/>

- [5-10%](https://arxiv.org/pdf/2105.08777) women in free software (~1% in Debian), vs [~20%](https://rootstack.com/en/blog/women-tech-2024-increasing-their-presence-development-world) in computing in general
- LinuxFR melting down over a single inclusive dot, suddenly agonizing for dyslexic readers
- 32 militants emerging from every woodwork the moment an event is announced women-only / chosen-mix
    - e.g. LUGate @ Strasbourg: reaction on the LUG mailing list to the Cybercabanes workshop by Hackstub/Hacqueen in 2022
- Endless testimonies from people who never felt legitimate — and the sheer effort of fitting in
- *"There's a trans flag in my UI — but technology should stay neuuuuuutral"*

<center>
<img src="img/845a5f4e-1527-4381-83ce-fada33d93568.png" style="height: 7em;" />
<img src="img/0eab6ac4-5945-4ebb-b61a-554c89b2c61f.jpg" style="height: 7em;" />

Apparently "displaying a trans flag on March 31st (trans visibility day)" = "pushing ideology" (help) 🤦
</center>

---

## Check your privileges

The typical free-software militant: young, able-bodied, white, cis, straight, master's degree or proudly self-taught, born in the West

<center>
<strong>→ How subversive can you really be, building emancipatory alt-tech<br/>from the global top 0.1% of privilege?</strong>
</center>

<br/>

- [5-10%](https://arxiv.org/pdf/2105.08777) women in free software (~1% in Debian), vs [~20%](https://rootstack.com/en/blog/women-tech-2024-increasing-their-presence-development-world) in computing in general
- LinuxFR melting down over a single inclusive dot, suddenly agonizing for dyslexic readers
- 32 militants emerging from every woodwork the moment an event is announced women-only / chosen-mix
    - e.g. LUGate @ Strasbourg: reaction on the LUG mailing list to the Cybercabanes workshop by Hackstub/Hacqueen in 2022
- Endless testimonies from people who never felt legitimate — and the sheer effort of fitting in
- *"There's a trans flag in my UI — but technology should stay neuuuuuutral"*

<center>
<img src="img/845a5f4e-1527-4381-83ce-fada33d93568.png" style="height: 7em;" />
<img src="img/0eab6ac4-5945-4ebb-b61a-554c89b2c61f.jpg" style="height: 7em;" />

Apparently "displaying a trans flag on March 31st (trans visibility day)" = "pushing ideology" (help) 🤦
</center>


<img src="img/98221104-d600-4968-ab23-a99e818c9e89.gif" style="position: absolute; bottom: 3em; left: 35em; height: 9em;" />
<img src="img_en/d01542b9-c799-4729-b4f5-9344b31bc047.png" style="position: absolute; transform: rotate(-20deg); bottom: 10em; left: 9em; width: 40em;" />



---

<center  style="padding-top: 2em;">
<img src="img_en/e821f2a0-7ff9-4e9d-aa52-ecaaec4a6741.jpg" style="height: 25em;" />
</center>

---

## Oh, and ecology — that's a subject too


<center style="padding-top: 3em;">
<img src="img_en/07f8115e-ab19-47cd-8b38-f31076c5f9f5.png" style="height: 17em;" />
<span style="display: inline-block; width: 100px;"></span>
<img src="img_en/90ef0c11-4c90-4d2d-b3b0-07879dd421bd.png" style="height: 17em;" />
</center>
<div style="padding-left: 350px;"><small>(visual idea <a href="https://louisderrac.com/conferences/libre-acceptable/">stolen from Louis Derrac</a>)</small></div>

<center style="font-weight: bold; padding-top: 1em;">
    → A real chain: software people can run → hardware they buy → manufactured → mined
    <br/>
    and an answer to "who on this planet can actually use this software"
</center>


---


## Free software as technocracy / do-ocracy


<center>
    <img src="img/c32d9f49-5292-447a-acc7-f05000796181.png" style="height: 25em;" />
</center>

---

## Free software as technocracy / do-ocracy


<center>
    <img src="img_en/48a2df53-1e9f-4d18-b4dd-572656788056.png" style="height: 25em;" />
</center>

---

## "Just contribute", "Just send a PR"

<center>
    <img src="img/6088c97d-3653-42f4-81f9-ad5b6f9197bc.jpg" style="height: 25em;" />
</center>

---

## Firefox Ideas

<center>
    <img src="img/0872871a-39f1-4cec-af16-695d379b5206.png" style="height: 25em;"/>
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
Fine models of governance ... with limits.

<strong>Especially when the people impacted can't necessarily "do"...</strong>

Which is exactly what domination by a tool looks like ...
</center>

---

## Deconstructing techno-elitism

The free-software crowd:
- *"Just contribute"*
- *"For people to emancipate themselves, they need to know how to code, use the command line etc."*
- *"`Docker` is easy"* <small>(well no, actually not)</small>
- *"You should really use BSDFromScratch with NixPkgs on a Hurd kernel, that's what I use for my website's Kubernetes cluster"*

<br/>

Worse: <strong style="text-decoration-line: underline; text-decoration-thickness: 3px;">users themselves have internalized the elitism</strong>:
- *"I'm useless at computing"*
- *"I'm a noob, I use the graphical interface instead of the command line"*
- "The tool can't be wrong" (Valérie from accounting at Coopaname: *"It says I'm not allowed — so I must not be allowed."* <small>Spoiler: she was allowed</small>)

<br/><br/>
<center>
Generally, <strong>computing is lived as magic</strong>

and above all, <strong style="text-decoration-line: underline; text-decoration-thickness: 3px;">people self-declare as non-experts</strong> (self-flagellating even) — <strong style="text-decoration-line: underline; text-decoration-thickness: 3px;">therefore unfit to criticize or question the tool</strong>
</center>

---

## Being a proletarian vs being a craftsperson

Computing tools are **means of production**

They define **certain rules of society** (e.g. social platforms)

or **how you do your job** (e.g. accounting software) (see also [*Code is law* -- Lawrence Lessig](https://framablog.org/2010-05-22/code-is-law-lessig/))

**The tool conditions the way we use it, work, and think**

- Permitted only to use the tool, never to judge it — <strong style="text-decoration-line: underline; text-decoration-thickness: 3px;">that is the proletarian condition of computing</strong>
- Adapting yourself to a tool that doesn't fit
- Accepting the suffering the tool causes
- Denying your own expertise as the person who uses it and needs it


<div style="width: 75%; text-align: center; margin: auto; padding-top: 2em;">
The first people who know how a tool should work<br/>
are the people who use it.
<br/>
    <br/>
<strong>
    Emancipation is power over your tool: <span style="text-decoration-line: underline; text-decoration-thickness: 3px;" >being a craftsperson</span> —<br/>
    understanding how it works,<br/>
    and saying out loud how it should work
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

This is my working tool.

I know how I use it — I have the right to know how it works

<strong>I'm not a dev, but <span style="text-decoration-line: underline; text-decoration-thickness: 3px;" >I'm allowed to look at my tool critically</span></strong>

<strong>I'm not a dev, but <span style="text-decoration-line: underline; text-decoration-thickness: 3px;" >I'm legitimate in saying how it should work</span></strong>

<strong>I'm not a dev, but <span style="text-decoration-line: underline; text-decoration-thickness: 3px;" >my opinion deserves to be taken into account</span></strong>

It's not up to humans to adapt to the tool

It's up to the tool to fit humans
</center>

---

## Making society: power to the users

- Expecting people to emancipate by becoming developers is a liberal, individualist, utterly detached fantasy
- Emancipation is collective: it means **working together — making society**
- **Users should have power over the tool, through the developers**
- Developers cannot be volunteers trading their free time for power
- **Break the boundaries: devs and users should be colleagues, friends, comrades in struggle**


<center>
<img src="img_en/296fd933-3bb2-4643-8598-d07427be633e.png" style="height: 17em;" />
</center>

- A whole culture to invent. A good vibe in project-communities like [YesWiki](https://yeswiki.net/), [TiBillet](https://tibillet.coop/)
- (Users must feel legitimate, and devs must reach out — or none of this happens)


---

## Stop sacralizing technology, start sacralizing humans

*"A system is the reflection of the structure of the collective that designed it."* ([Conway's law](https://en.wikipedia.org/wiki/Conway%27s_law))

<br/>
<center>
Current dev platforms are <strong>centered on the technical</strong>:<br/>
the code, the issues, the PRs, the pipelines

<br/>

What about platforms centered on
<strong>usage, needs, lived experience, design, deciding together ... ?</strong>
</center>
<br/>

(A whole culture to invent...)

Stop burying your head in the sand about the business model
- The biggest cost of a project is not its development, it is the invisible work of maintenance
    - (hmm, doesn't that somehow echo feminist struggles?)
- To hell with "project" logic
- Some tools are so essential they should be funded like a public service
- ...
- (Can any of it survive a capitalist world, though?)

---

## Conclusion

<center>
<img src="img/86ae9535-a8c0-4def-b45f-e6dc32fd468d.png" style="height: 2.5em;" />
</center>

**Free software is 40. Politically obsolete — for 10-15 years now, at least.** (Hello?)

**Free software: the digital social-democracy (social-technocracy)?**
- Never meant to be an end in itself — a stepping stone towards "real commons"
- Too comfortable cozying up to — being eaten by — capital, it keeps no political or emancipatory substance
- Dominated by white cis straight men, many wildly off the mark on gender, ableism, inclusivity... "Technology is neutral" (help)
- The blinders of purity politics block all progress <small>(... cf. SSPL, the CHATONS schism, post-free licenses, ...)</small>

<br/>

**Time to anchor our alt-tech somewhere else — a charter? — for something ethical, convivial, inclusive, ecological, acceptable, emancipatory, anarchist ...**
- transparent, horizontal, *collective* governance, ***with*** the users
- respect for all impacted humans
- accessible, internationalized, ...
- sustainable, reasonable use of resources
- no deceptive interfaces or other toxic features
- ...

**Money? 👏👏👏🎵 There is some! 👏👏👏🎶 But it is all earmarked for AI! 👏👏👏🎵**



---

<div style="display: flex; margin: 0.5em auto; width: 75%;">
    <img src="img_en/2e3113ec-a195-4cc8-a0c5-90aeacf35257.png"  style="height: 6em;" />
    <div style="display: inline-block; flex-grow: 1;"></div>
    <img src="img_en/fb49da48-482d-4bd3-a022-844b748c512a.png" style="height: 6em;" />
</div>

<center>
<img src="img_en/2cfaac48-5f42-4a0f-9b53-3bfd1a08cb9d.png" style="height: 12em;" />

<h4>Slides URL: <a href="https://link.infini.fr/imposture">link.infini.fr/imposture</a></h4>
</center>

<div style="display: flex; margin: 0.5em auto; width: 75%;">
    <img src="img/ed91a340-cdbd-4c59-9b7a-7c4f1114ab22.jpg" style="height: 6.5em;" />
    <div style="display: inline-block; flex-grow: 1;"></div>
    <img src="img/b1fd12ad-0801-4523-b51e-f6a7a6461d5c.jpg" style="height: 6.5em;" />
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
