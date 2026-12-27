<a href="https://navjeetsingh.vercel.app"><picture>
<source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="art/name-dark-still.webp">
<source media="(prefers-reduced-motion: reduce)" srcset="art/name-light-still.webp">
<source media="(prefers-color-scheme: dark)" srcset="art/name-dark.webp">
<img src="art/name-light.webp" alt="Navjeet Singh, in green liquid letters that tear apart, glow orange and grow back" width="100%">
</picture></a>

I trained a model, wrote a protocol and evolved a universe. All three are running. **[Come and break them.](https://navjeetsingh.vercel.app)**

I build whole products, from the database to the last button, mostly in Python, TypeScript and C. Every banner here was filmed from the real thing on my website, where you can play with it yourself.

<h3><picture><source media="(prefers-color-scheme: dark)" srcset="art/heading-fumetti-dark.webp"><img src="art/heading-fumetti-light.webp" alt="Fumetti puts words beside faces" width="100%"></picture></h3>

<a href="https://navjeetsingh.vercel.app/#fumetti"><picture>
<source media="(prefers-reduced-motion: reduce)" srcset="art/fumetti-still.webp">
<img src="art/fumetti.webp" alt="Who's talking? A meeting as a comic page. Each person's words appear in a balloon beside their face" width="100%">
</picture></a>

For somebody who can follow one voice, but not four at a dinner table. I trained the model that finds the speaker: half a million weights, 67 recorded meetings. On five meetings with people it had never seen, 0.3% of 10,061 words got a wrong name. For 34.7% it said it didn't know. It all runs in a browser tab, and no sound or picture leaves the computer.

**[Open Fumetti](https://usefumetti.vercel.app)** in Chrome on a strong laptop (the first start downloads 660 MB), or read **[its code](https://github.com/MadaraUchiha-tech/fumetti)**. Python, PyTorch, ONNX, TypeScript, React.

<h3><picture><source media="(prefers-color-scheme: dark)" srcset="art/heading-bhttp-dark.webp"><img src="art/heading-bhttp-light.webp" alt="bhttp is HTTP in binary, from the spec up" width="100%"></picture></h3>

<a href="https://navjeetsingh.vercel.app/#bhttp"><picture>
<source media="(prefers-reduced-motion: reduce)" srcset="art/bhttp-still.webp">
<img src="art/bhttp.webp" alt="Change one byte. As single bytes of a request turn, the server's answer goes from 200 to 404, to 405, and to waiting" width="100%">
</picture></a>

I designed the protocol in two pages, then wrote a server and a client in about 1,000 lines of C without libraries. A second version in Python shares no code with the first, and the two talk to each other. All 42 tests pass, down to requests that arrive one byte at a time.

**[Turn a byte](https://navjeetsingh.vercel.app/#bhttp)**, or read **[the spec and the code](https://github.com/MadaraUchiha-tech/bhttp)**. C11, Python.

<h3><picture><source media="(prefers-color-scheme: dark)" srcset="art/heading-quanta-dark.webp"><img src="art/heading-quanta-light.webp" alt="Quanta rewrites its own laws of physics" width="100%"></picture></h3>

<a href="https://quanta-universe.vercel.app/play/"><picture>
<source media="(prefers-reduced-motion: reduce)" srcset="art/quanta-still.webp">
<img src="art/quanta.webp" alt="Bend two laws of nature. Waves of colour roll over the screen, are torn by a hand and close again" width="100%">
</picture></a>

A universe on your graphics card. It scores its own thirteen constants of nature, keeps the best set it has found and mutates it. Meanwhile, creatures steered by small neural networks live in it, breed, and pass on what works. No libraries, no build step.

**[Enter the universe](https://quanta-universe.vercel.app/play/)**, or read **[its code](https://github.com/MadaraUchiha-tech/quanta)**. JavaScript, WebGL2.

<h3><picture><source media="(prefers-color-scheme: dark)" srcset="art/heading-clawback-dark.webp"><img src="art/heading-clawback-light.webp" alt="Clawback gets back what suppliers overcharge" width="100%"></picture></h3>

<a href="https://useclawback.vercel.app"><picture>
<source media="(prefers-reduced-motion: reduce)" srcset="art/clawback-still.webp">
<img src="art/clawback.webp" alt="Find the £16.15. On a photographed invoice, four overcharged lines are marked one after the other until they add up to £16.15" width="100%">
</picture></a>

A restaurant photographs an invoice, and Clawback checks every line against the agreed prices, writes the claim and follows it until the credit note is there. On 50 blurred, tilted test invoices it read 430 of 433 lines correctly and asked about the rest. It never claims the same cent twice.

**[Open Clawback](https://useclawback.vercel.app)**, no account needed, or read **[its code](https://github.com/MadaraUchiha-tech/clawback)**. Python, FastAPI, PostgreSQL, React.

<h3><picture><source media="(prefers-color-scheme: dark)" srcset="art/heading-doublebook-dark.webp"><img src="art/heading-doublebook-light.webp" alt="doublebook finds the bug that 21 tests missed" width="100%"></picture></h3>

<a href="https://navjeetsingh.vercel.app/#careslot"><picture>
<source media="(prefers-reduced-motion: reduce)" srcset="art/careslot-still.webp">
<img src="art/careslot.webp" alt="20 patients, 1 appointment. Without a queue, several patients are booked at once. With the queue, exactly one is" width="100%">
</picture></a>

My clinic app, CareSlot, passed all of its tests and still gave one doctor two patients at the same time. So I wrote doublebook, which makes requests arrive together in every order that matters. It found the bug on the fifth. **[The fix](https://github.com/MadaraUchiha-tech/devsecops-python/commit/ad24f79)** locks the doctor's row, and a test now sends 20 bookings to a real PostgreSQL at once.

Read **[doublebook](https://github.com/MadaraUchiha-tech/doublebook)** or **[CareSlot](https://github.com/MadaraUchiha-tech/devsecops-python)**. Python, PostgreSQL, Docker.

<h3><picture><source media="(prefers-color-scheme: dark)" srcset="art/heading-twokey-dark.webp"><img src="art/heading-twokey-light.webp" alt="Twokey makes AI agents ask first" width="100%"></picture></h3>

<a href="https://twokey-gateway.vercel.app"><picture>
<source media="(prefers-reduced-motion: reduce)" srcset="art/twokey-still.webp">
<img src="art/twokey.webp" alt="It takes two. Two people press their keys, the drops flow together, and only then is £420 paid" width="100%">
</picture></a>

An AI agent wants to pay £420 back to a customer. Twokey stands in between: rules decide what may run, what is refused, and what waits for one person or two. What they approve is exactly what gets sent.

**[Open Twokey](https://twokey-gateway.vercel.app)**, or read **[its code](https://github.com/MadaraUchiha-tech/twokey)**. TypeScript, PostgreSQL, MCP.

<h3><picture><source media="(prefers-color-scheme: dark)" srcset="art/heading-bugs-dark.webp"><img src="art/heading-bugs-light.webp" alt="Bugs I found in other people's code" width="100%"></picture></h3>

- **[Django REST framework](https://github.com/encode/django-rest-framework/issues/10187)**: upload two photos under the same name in a nested form, and one vanished without an error. A maintainer confirmed it.
- **[SQLAdmin](https://github.com/smithyhq/sqladmin/pull/1216)**: sorting a list crashed when two of its columns led to the same table. My fix is in review.
- **[Strawberry GraphQL](https://github.com/strawberry-graphql/strawberry/issues/4924)**: its Base64 type skipped letters it didn't know and handed back the wrong bytes. Reported with a test.

The people in the Fumetti banner are from the [AMI Meeting Corpus](https://groups.inf.ed.ac.uk/ami/corpus/), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), coloured by me.
