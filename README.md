# Navjeet Singh

I build backends, mostly in Python and TypeScript, and I like the bugs that only show up when two things happen at once. Five projects and two open-source bugs, each with something you can check yourself.

## [Twokey](https://github.com/MadaraUchiha-tech/twokey): an approval gateway for AI agents

<a href="https://twokey-gateway.vercel.app"><img src="https://raw.githubusercontent.com/MadaraUchiha-tech/twokey/main/docs/calls.png" alt="An AI agent asked to refund 420. One person has approved it, and it waits for a second one." width="100%"></a>

An agent that can issue refunds can also issue the wrong ones. Twokey sits between the agent and its tools: safe calls go through, forbidden ones stop, and risky ones wait until a person approves exactly what will be sent.

- **A call is sent at most once**, even if two people press Approve while the agent asks again.
- **A tool that changes its description is blocked** until someone trusts the new version, because agents do what descriptions say.
- **Tested for races with doublebook**, the next project on this page. Take out one lock, and it finds an order in which a refund is denied and paid anyway.

TypeScript, React, PostgreSQL and the Model Context Protocol. **[Try the live demo](https://twokey-gateway.vercel.app)**, no account needed.

## [doublebook](https://github.com/MadaraUchiha-tech/doublebook): finds race conditions in apps that use PostgreSQL

My clinic booking app passed all 21 of its tests and still let two patients book the same doctor at the same time. So I wrote a tool that finds that kind of bug. It sits between an app and PostgreSQL, holds every statement, and tries the orders two requests can run in until one goes wrong:

```text
     Asha                                    Bilal
  1  SELECT uses_left FROM coupons ...
  2                                          SELECT uses_left FROM coupons ...
  3                                          INSERT INTO claims ...
  4                                          UPDATE coupons SET uses_left = 0 ...
  5                                          COMMIT
  6  INSERT INTO claims ...
  7  UPDATE coupons SET uses_left = 0 ...
  8  COMMIT
     200                                     200        one coupon, used twice
```

The app doesn't change, and it can be written in any language, because all the tool reads is PostgreSQL's wire protocol. [How it works, and what I got wrong first](https://github.com/MadaraUchiha-tech/doublebook/blob/main/docs/design.md).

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

## [CareSlot](https://github.com/MadaraUchiha-tech/devsecops-python): a clinic booking app and its whole path to production

FastAPI, SQLAlchemy and PostgreSQL behind a React front end. doublebook found a double booking in it on the 5th order it tried. [The fix](https://github.com/MadaraUchiha-tech/devsecops-python/commit/ad24f79) locks the doctor's row, and a test now sends 20 bookings at once and expects one to win.

Each stage of its pipeline has to pass before the next one starts:

```text
lint + API tests ────────┐
frontend build ──────────┤
Terraform + Helm checks ─┼─▶ build + scan images ─▶ test deploy ─▶ version in Git ─▶ Argo CD
secret scan ─────────────┘
```

A fixable high or critical vulnerability in an image stops the release. [See a full run](https://github.com/MadaraUchiha-tech/devsecops-python/actions/runs/51780689162).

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
