# Navjeet Singh

I build products from the database to the last button, mostly in Python and TypeScript. Seven projects and two open-source bugs, each with something you can check yourself.

## [Fumetti](https://github.com/MadaraUchiha-tech/fumetti): captions that sit beside the person who is speaking

<a href="https://usefumetti.vercel.app"><img src="https://raw.githubusercontent.com/MadaraUchiha-tech/fumetti/main/docs/pictures/table.webp" alt="Four people in a meeting; a speech balloon beside the man who is talking fills with his words" width="100%"></a>

Somebody who hears badly can follow one person, but not four at a dinner table. Fumetti watches and listens through a laptop and writes each person's words in a speech balloon beside their face. All of it runs in the browser; no sound or picture leaves the computer.

- **I trained the model that finds the speaker**: half a million weights, learned from 67 recorded meetings, that matches moving mouths to the sound.
- **It would rather say "Someone" than the wrong name.** On five meetings with people it had never seen, 0.3% of 10,061 words got a wrong name, against 14.5% for speaker recognition by voice alone. The price: for 34.7% it says it doesn't know.
- **The rules of the test were fixed before it was run, once.** The weak results are in the README next to the good ones. Nobody who hears badly has tried it yet.

Python, PyTorch, ONNX, TypeScript and React. **[Try it](https://usefumetti.vercel.app)** in Chrome on a strong laptop; the first start downloads 660 MB.

## [Clawback](https://github.com/MadaraUchiha-tech/clawback): finds what suppliers overcharge, and gets the money back

<a href="https://useclawback.vercel.app"><img src="https://raw.githubusercontent.com/MadaraUchiha-tech/clawback/main/docs/images/invoice.webp" alt="A photographed supplier invoice with four overcharged lines marked in pink, and the claim for £16.15 next to it" width="100%"></a>

A restaurant photographs an invoice when the delivery arrives. Clawback reads every line and compares it with the agreed prices and with what was in the van. Then it writes the claim, gives the supplier a page to answer on, and keeps track until the credit note is there.

- **It only accuses when the numbers prove it.** On 50 generated invoices it had never seen, blurred and tilted like bad phone photos, it read 430 of 433 lines right. No invoice that it accepted by itself had a mistake, and it asks about the rest.
- **Every cent is claimed at most once**, even if a line is overpriced, short and added up wrong at the same time. Each test run checks this on 2,000 random lines.
- **Photos stay on the server.** The reading is done by an open-source model and arithmetic, without an AI company.

Python, FastAPI, PostgreSQL, React and TypeScript. **[Try the live demo](https://useclawback.vercel.app)**, no account needed.

## [Quanta](https://github.com/MadaraUchiha-tech/quanta): physics that evolves its own laws

<a href="https://quanta-universe.vercel.app/play/"><img src="https://raw.githubusercontent.com/MadaraUchiha-tech/quanta/main/site/assets/quanta.gif" alt="Quanta running: spiral waves of colour with small glowing creatures moving through them" width="100%"></a>

The field is a complex Ginzburg–Landau equation, solved in a fragment shader on your graphics card:

```math
\partial_t \psi = r\psi + D(1 + i\alpha)\nabla^2_\tau \psi - (1 + i\beta)|\psi|^2\psi + \lambda G(\psi)
```

- **The laws evolve.** Thirteen constants define the physics. Every 2,400 steps the simulation scores them and mutates the best set it has found.
- **The creatures learn by breeding.** Each one is steered by its own neural network (12 inputs, 8 hidden, 5 outputs), and its young inherit mutated weights.
- **Nothing to install.** Plain JavaScript and WebGL2, with no dependencies and no build step.

**[Run it in your browser](https://quanta-universe.vercel.app/play/)**

## [bhttp](https://github.com/MadaraUchiha-tech/bhttp): HTTP as a binary protocol

I wrote a two-page spec, then a server and client for it in about 1,000 lines of C11 with no libraries. This is the start of a real request, byte for byte:

```text
00 35                                        length    53 bytes
01                                           type      HEADERS
01                                           flags     END (no body follows)
00 00 00 01                                  request   1
01 00 03 47 45 54                            field     :method = GET
02 00 0b 2f 69 6e 64 65 78 2e 68 74 6d 6c    field     :path = /index.html
```

To test the C, I wrote the protocol a second time in Python, sharing no code, and made the two talk to each other.

```console
$ make test
  ok    pipelined requests answered in order
  ok    frame split into 1-octet TCP writes
  ok    404 for traversal: /../, %2e%2e, symlink out of root
  ok    400 for malformed request (value length overruns), then connection still works
  ok    unknown frame types (0x02, 0x7f, 0xff; 0, 5, 65535 octets) are skipped
  ...
42/42 passed
```

## [CareSlot](https://github.com/MadaraUchiha-tech/devsecops-python): a clinic booking app and its whole path to production

FastAPI, SQLAlchemy and PostgreSQL behind a React front end. It passed all 21 of its tests and still let two patients book the same doctor at the same time. [The fix](https://github.com/MadaraUchiha-tech/devsecops-python/commit/ad24f79) locks the doctor's row, and a test now sends 20 bookings at once and expects one to win.

Each stage of its pipeline has to pass before the next one starts:

```text
lint + API tests ────────┐
frontend build ──────────┤
Terraform + Helm checks ─┼─▶ build + scan images ─▶ test deploy ─▶ version in Git ─▶ Argo CD
secret scan ─────────────┘
```

A fixable high or critical vulnerability in an image stops the release. [See a full run](https://github.com/MadaraUchiha-tech/devsecops-python/actions/runs/51780689162).

## Two smaller tools

**[Twokey](https://github.com/MadaraUchiha-tech/twokey)** makes an AI agent ask before it does something risky, such as paying a refund. A person approves exactly what will be sent. [Live demo](https://twokey-gateway.vercel.app).

**[doublebook](https://github.com/MadaraUchiha-tech/doublebook)** finds bugs that only show up when two people use an app at the same moment. It found the one in CareSlot on the 5th order of events it tried.

## Open source

**[SQLAdmin #1216](https://github.com/smithyhq/sqladmin/pull/1216)** (in review). Sorting or searching through two foreign keys to the same model returned a 500, because one table was joined twice under the same name. The second path now joins an alias.

```diff
- stmt = stmt.outerjoin(relationship_attr)
+ stmt = stmt.outerjoin(getattr(model, part).of_type(target))
```

**[Django REST Framework #10184](https://github.com/encode/django-rest-framework/discussions/10184)** (reported). Repeated form values inside a nested list are dropped without an error. With file uploads, that means lost files.

```python
ManySerializer(data=QueryDict("items[0]tags=a&items[0]tags=b"))
# expected  {'items': [{'tags': ['a', 'b']}]}
# actual    {'items': [{'tags': ['b']}]}
```
