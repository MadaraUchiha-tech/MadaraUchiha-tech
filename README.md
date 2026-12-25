# Navjeet Singh

I build backends in Python and protocols in C. Three projects and two open-source bugs, each with something you can check yourself.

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

FastAPI, SQLAlchemy and PostgreSQL behind a React front end. The app is small on purpose. The work is in the pipeline, where each stage has to pass before the next one starts:

```mermaid
flowchart LR
    A[Lint and API tests] --> E
    B[Frontend build] --> E
    C[Terraform and Helm checks] --> E
    D[Secret scan] --> E
    E[Build and scan images] --> F[Deploy to a test cluster]
    F --> G[Commit new version]
    G --> H[Argo CD rolls it out]
```

A fixable high or critical vulnerability in an image stops the release. [See a full run](https://github.com/MadaraUchiha-tech/devsecops-python/actions/runs/38923171625).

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
