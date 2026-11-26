# Curiosities

## Findings

What turned up when the cartridge came apart, with the evidence alongside.
Everything on this page checks out by reading the binary; what isn't settled yet
is in [Open questions](CURIOSITIES.html).

### The demo is a recording

Left alone, the game starts a session that plays itself. There's no
intelligence behind it: there are 64 bytes at 0x584A carrying exactly the same
bits the joystick returns, and the input reader takes one every 32 frames. In
between it holds the previous direction, so the recording runs at a very coarse
rate and still does the job.

You can see it in the bytes themselves: `01` is up, `09` up and right, `11` up
and button. Not one value falls outside the controller's bit map.

And the length works out too. The demo runs 0x073C steps, which at one byte
every 32 is 58 of the 64 that are there. The run ends exactly where the next
routine's first instruction begins.

### Konami's hidden mark tells the builds apart

At the end of many of its cartridges Konami hid the catalogue number and the title in katakana; **Manuel Pazos** ([@ManuelPazosMSX](https://twitter.com/ManuelPazosMSX)) found it. Here not every build carries it:

| build | mark | where the content ends |
|---|---|---|
| first Japanese | no | 0x7E42, followed by 445 bytes of 0xFF padding |
| second Japanese | **yes, RC-701** | 0x7FFF, the cartridge's last byte |
| European | no | 0x7E71, followed by 398 bytes of 0xFF padding |

In the second Japanese build the cartridge ends in `14 01 AA`: twenty bytes of title, the **01** of RC-701 in BCD and the 0xAA that closes the mark. The title, backwards and in the house's own code, reads KE·tsu·KI·yo·KU · NA·N·KI·yo·KU · TA·"·I·HO·"·U·KE·N: ケッキョク ナンキョク ダイボウケン.

The fourth build going around, the one that differs from the second Japanese in just two bytes (see [the versions](THE-VERSIONS.html)), carries it too.

### The first thing the cartridge does is write over the BIOS

Between bringing the machine up and starting the game sit these four
instructions:

```asm
    ld hl,0411fh      ; source: three bytes that read C3 00 00, i.e. jp 0000h
    ld de,00000h      ; destination: 0x0000, the BIOS entry point
    ld bc,00003h
    ldir
```

On an MSX that does absolutely nothing, because 0x0000 is ROM and the write
goes nowhere.

The cartridge's other two builds carry none of this: neither the first Japanese
version nor the European one has these four instructions, not even the three
loose bytes at 0x411F. It belongs to this one.

What it does is settled by reading the bytes, and **what it is for is settled
by a fourth build**: the second Japanese one with two bytes changed, both of
them the target of this `ldir`, which goes from 0x0000 to `DESPACHA`, the
dispatch table nothing returns from. It is a **guard against running the
cartridge from RAM**, and the whole story is in [the versions](THE-VERSIONS.html).

### There's a base you never reach

The cartridge carries eight base names and the route has ten stops. Seven of
those names cover the ten —the United States turns up three times and Australia
twice— and the eighth, **NEW ZEALAND**, is asked for by nobody.

Checked three separate ways, because one check isn't enough here:

- it isn't among the name table's ten entries;
- no instruction points at it, walking only instruction starts;
- and not one of that string's twenty addresses appears as a word anywhere in
  the cartridge's 16 KB.

The other seven do show up pointed at, so the check works and NEW ZEALAND's
zero means something.

### The seal comes out of the hole in eight steps

Three of the seven obstacles —the holes— have a seal come out of them (the
fish comes out too, at step seven), and it's all there in the cartridge: eight
frames, one per step from 7 to 14, with the table at 0x78C1. That table's
index is easy to read backwards, and the mistake is a convincing one: it looks
like the obstacle type and it's **the step it's on**. Read the other way you
get pointers that walk off the end of the cartridge; read right, you get eight
in a row, and the last frame ends exactly on the one that hides the seal,
which in turn ends where code starts again.

The first three steps are two sprites and the remaining five are four, and each
frame carries three variants. But all three carry the same picture: the only
thing that changes is the X, because one seal comes up through the centre, one
veers right and one veers left. And from step 10 to 14 the same happens with the
other coordinate —the four pictures are always the same and it's the Y that
drops— so the seal doesn't deform as it approaches: it just moves.

And the colour isn't in there. The routine that assembles it copies three bytes
per sprite —position and picture— and **skips the fourth**, which is precisely
the colour one: that was left in place by the attribute list, which gives the
first sprite black and the other three dark red. Since on an MSX the
lowest-numbered sprite goes in front, the black one ends up on top and what you
see is a brown seal with a dark face.

### The clouds come at you and pass overhead

There are four clouds in the sky, and they aren't part of the scenery: they're
four sprites the game drives separately. They come up at fixed spots, rise up
the screen at a rate set by the penguin's speed —half of it, exactly— spread
outwards with a drift of their own each (-1, +1, -2 and +2) and change picture
along the way, to a bigger one.

All of that together is perspective: the cloud grows and spreads because you're
closing on it, and it rises because it ends up passing over your head. At the
very top it switches off and comes back up from below.

And they only show up in a real game. In the demo the sky is empty.

### The yellow feet aren't a new picture

When the penguin falls down a hole and flails about in there, you can see two
yellow feet moving. There's no new sprite for that: it's **the same sprite that
serves as his shadow**, with two instructions changing its colour from dark
blue to yellow. From then on it's just a matter of feeding it the three
flailing pictures, and on the way out another instruction gives it back its own
picture and its shadow colour.

It's the same idea used all over the cartridge: **a sprite's colour doesn't
live in its picture**, it lives in its entry in the attribute table. So
anything can be recoloured without touching a single byte of artwork, and
that's what's done with the shadow here, with the seal —whose dark face is a
second black sprite laid over the red body— and with the flags, all ten of
which come out of the same pair of sprites with their two colours swapped.

### And one yellow sprite that never shows up

The attribute list has one entry set up completely —number 14, with its picture
and its yellow colour in place— that never appears in play. And the picture is
not just anything: it's **a sun**, a disc of yellow spikes. It's built with its
vertical coordinate at 0xE0, which is off the screen, and nobody ever changes
it: there isn't a single instruction writing to that entry, the chain that
rebuilds the sprites on the way out of the water stops at the one before it,
and the other copies start higher up or end lower down.

So the cartridge loads the picture, reserves its slot, gives it a colour… and
leaves it out of frame.

And this isn't deduced from reading the binary. Over a twenty-five minute
recorded game, a watchpoint on that entry's four bytes says the only things
touching it are sweeps of the whole table —the sprite clear, the list copier—
and none of them is aiming at it; when the game ends it's still got its vertical
coordinate at 0xE0. And changing **just those two position bytes** in a copy of
the cartridge, without touching its picture or its colour, brings it into the
sky where it shows perfectly: a yellow spiked sun against the blue.

### The alphabet has no F

The typeface is laid out so a tile's number is its ASCII minus 0x20, so A is
0x21, B is 0x22 and so on. By that arithmetic, F ought to be at 0x26.

It isn't: that tile holds a different picture, in all three thirds of the
screen. And the one word in the whole game that needs an F —**FRANCE**, the
route's first base— brings its own: its string doesn't use 0x26 but 0xC9, a
lone F kept apart, nowhere near the alphabet.

### Half of talking to the screen was never used

The routines dealing with the graphics chip come in pairs: one to write and its
exact twin to read. Both writers are used constantly, ten and six times
respectively.

Neither reader is called by anyone. And that can be said flatly, because one of
their addresses **never appears in the 16 KB at all**, and the only appearance
of the other is the call its own dead twin makes to it.

This game never reads the screen. It only writes.

### There's a two-player mode left in the wiring

There's a routine that writes a string followed by a `1` or a `2`, taken from
bit 7 of the flag word. Nobody calls it —its address doesn't appear in the
cartridge— and on top of that nobody ever sets that bit, because the only two
values ever written there are 0x40 and 0x50.

Matching that, the panel's label reads **1P**, fixed, written into the label
string as one more constant.

### The tables give themselves away

Working out where a table ends is usually the worst part of a disassembly,
because the size isn't written down anywhere and getting it wrong raises no
error at all.

In this cartridge nearly all of them say so. The table's last word ends exactly
on the byte where its own first destination starts, so only one size is
possible: try N entries and only one N closes. It works for the six jump
tables, the ten stages, the ten flags, the seven horizons, the twenty-four
sounds and the five stretches of the finish.

And there's a second house trick, this one to save instructions: **three tables
are pointed at one byte before they begin**, because their index is never zero
and that saves a `dec a`. The byte-zero of one of them is the last byte of a
`jp`; of another, a stray `ret` that serves as data without ceasing to be a
`ret`.

### The seven obstacles tile their region without a byte left over

Between 0x6BE9 and 0x7241 there are 92 pieces of artwork, and the only clue to
what they're for is that the obstacle table's seven pointers land inside.

Chain the fifteen steps each obstacle lasts and this comes out:

    type 3   6BE9 -> 6D85      type 2   7091 -> 7150
    type 4   6D85 -> 6F19      type 6   7150 -> 71C8
    type 0   6F19 -> 6FD2      type 5   71C8 -> 7241
    type 1   6FD2 -> 7091

Each chain ends precisely where the next begins, and the last ends precisely at
the end of the region. The seven share out all 92 pieces with nothing spare and
nothing missing, and that confirms both the fifteen-step count and that the
chaining is being read correctly.

A nice detail from that: all seven pointers point at an **empty** block. It
isn't a misreading — an obstacle's first step draws nothing because it's still
behind the horizon, and two of the seven carry two empty steps.

### What looks like an inverted throttle is a period

The table governing speed has four destinations, one per combination of up and
down. Pressing nothing does nothing, pressing both does nothing either, and the
other two do the obvious thing: up accelerates and down brakes.

It reads backwards very easily, because **up is the one that SUBTRACTS**. And it
subtracts because 0xE100 doesn't hold the speed but the period: how many frames
go by between two advances. Its three uses say so. Two countdown timers are
reloaded from it —the distance one with half of it, at 0x46DC, and the track one
with a quarter, at 0x5334— and the speedometer has to invert it with a `cpl` to
draw the bar. Less period is more speed, and flat out is 8.

They don't cost the same, either. Each step of acceleration takes twelve frames
and each step of braking only four, so the penguin lets his speed go three
times faster than he picks it up.

### The two tables of twelve that aren't the same thing

Next to the sound player sit two twelve-byte tables, right up against each
other. The first is a chromatic octave, and it shows: the twelve periods land
0.09 semitones from equal temperament.

The second invites the same reading, and isn't. Measured as a scale it gives
15.8 semitones, which is no scale at all. What it actually is shows in the code
that uses it: each note's high nibble indexes it to get **how long the note
lasts**. They're durations, and they run from 5 to 100 frames.

### Silence is a stream that ends on its first byte

Of the twenty-four sound pointers, the first points outside the cartridge.
That's not a mistake: sound zero is never asked for, so that entry is never
read.

And the last three all point at the same byte, which is an `0xFF`, the end of a
stream. That's the silence, and it's what the startup asks for to leave the
chip quiet before anything starts.

## Open questions

Every byte of the cartridge has an owner, the listing gives the original back
byte for byte, and all 394 labels have it written down what they do. But that
isn't a list of ticked-off homework: this page says exactly what those numbers
mean, and what's left to find out.

### What each obstacle actually is

All seven are fully described from the inside —their artwork, their fifteen-step
chain, their two collision windows, what sound they make and what they score—
and three of them are known to be holes as well, because they're exactly the
three the fish comes out of.

What isn't settled is what you'd call each one looking at it. That types 5 and
6 get collected and pay 500 points is in the code; whether that's a flag, a
clump of ice or something else needs eyes on it. That's an afternoon with an
emulator, not an investigation.

### What hasn't been measured in an emulator

Everything this repository says comes from reading the binary, and that has a
very specific limit: **what you read explains what the program does, not what
the player sees**. The site's images are a strong check that the graphics are
where we say they are —get the video memory layout wrong and you'd get noise
instead of penguins— but they're no substitute for watching the game run.

That pass is still missing: boot the cartridge in an emulator, check what's on
screen against the listing, and use it to close the question above.

### What is settled, and why it can be said

So it's clear what backs each figure:

- **It reassembles byte for byte.** The published listing assembles and the
  sha256 of the result is the cartridge's. This isn't a partial check: if a
  comment had eaten a byte, that line wouldn't appear.
- **Not one byte unexplained.** All 16384 split into 5947 of code the tracer
  reaches by genuinely following the flow, and 10437 inside a declared range,
  each with the instruction that reads it written alongside.
- **No data range is read as code.** That's a separate check, and it's needed:
  a disassembly can reassemble perfectly and still be lying, if some artwork is
  being read as instructions. The bytes don't change, only what we say about
  them does.
- **No entry point falls inside a data range.** Seed the tracer with one badly
  deduced address and coverage inflates without any alarm going off, so there's
  a rule for exactly that.

### Two warnings for whoever comes next

**Axes and orderings are easy to read backwards, and getting them wrong raises
no error.** A 16x16 sprite is two halves of sixteen rows, not sixteen rows of
two bytes; read the other way it gives a convincing picture, but sliced into
strips. The same goes for the video memory bases: reading a colour table as if
it were artwork gives you something that looks like artwork. The only defence
is taking the bases from the code itself and looking at the result.

**And a call to the decompressor with no `ld hl` in front doesn't start from
scratch**: it carries on with the pointer the previous one left. That holds for
the source stream and for the destination in video memory too, which means the
order the calls run in matters. Walking the cartridge top to bottom call by
call does not reconstruct the same thing as executing it.
