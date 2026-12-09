# hypercubical/

a machine-checked model of two pieces of engine-psx in hypercubical, the language of the
hyperactivity toolchain: the 20.12 ground physics frame (`src/player.c`, "Default physics",
lines 1038-1133 at 81e3c9f) and the chunk lookup and probe points of `linecast()`
(`src/collision.c`). nothing outside this directory is touched.

| file | what it is |
|---|---|
| `fixed.hypercubical` | int32 20.12 numbers as words: wrapping add/sub/mul, signed order, `abs`, arithmetic `>> 12` |
| `physics.hypercubical` | one ground frame: pad response, slope factor, sonic 3 slip, cap, gsp → vx/vy |
| `linecast.hypercubical` | `chunk_pos` as the c computes it, a total lookup, probe points, mask nibble |
| `PROOF.txt` | the exact command and the checker's output |

## what is proved

physics, each by the checker computing every case:

- `ground-step-agrees-with-c`: the model equals the c on 600 random frames (pad, angle, rsin/rcos,
  gsp up to ±0x12000). the expected values come from the c of lines 1038-1133 compiled with gcc
  (harness below).
- `cap-holds`: |gsp| ≤ `x_max_spd` after the frame, for every gsp in -0x14000 .. 0x14000 and every
  pad, on a live slope.
- `friction-settles`, `friction-monotone`: with no pad on flat ground, every |gsp| ≤ 2·`x_friction`
  goes to exactly 0. every gsp in -0x8000 .. 0x8000 shrinks and never crosses 0.
- `gsp-mirror`: on flat ground, the frame from -gsp under the mirrored pad is the negation of the
  frame from gsp, for every gsp in -0x12000 .. 0x12000.
- `vx-floor-right`, `vx-floor-left`: vx is not mirror symmetric. `(vel.vz * rcos) >> 12` floors, so
  ±`x_accel` at rcos 0xfff gives vx 191 and -192.

linecast:

- `off-left`, `off-top`, `off-right`, `off-bottom`: for every layer, tile array, row and column, a
  probe with cx < 0, cy < 0, cx ≥ width or cy ≥ height is `none`, and no tile is read. these are
  proofs over all values, not sweeps. `off-minus-one` is the column -1 case.
- `c-pos-minus-one`, `c-offset-minus-two`, `c-reads-before-dead`, `c-reads-before-live`: the c at
  column -1 has `chunk_pos = -1` and reads `tiles[-1]`, byte offset -2. its verdict is whatever
  uint16 sits before the array: 0xffff gives no chunk, and 0x0005 sends the sensor into chunk 5.
- `total-agrees-with-c`: on a 5x3 layer with dead chunks, for every column -3 .. 7 and row -3 .. 5,
  the total lookup is `some` exactly where `chunk_pos ≠ -1`, with the same chunk as the c.
- `probes-in-segment`: for every uint8 magnitude, every `CDIR_FLOOR` probe lies in
  [vy, vy + magnitude].
- `mask-in-bounds`: for hpos 0..15, `mask[hpos >> 1]` indexes within `uint8_t[8]` and the shift
  is 4 or 0.

the total lookup corresponds to this c, which keeps every in-bounds result the same
(`total-agrees-with-c`):

```c
int16_t chunk = (chunk_pos < 0) ? -1 : leveldata->layers[layer].tiles[chunk_pos];
```

## run it

with a hyperactivity checkout at `$HX` and `make build/cubical` done there, from any scratch
directory (the checker writes its store into the working directory):

```sh
CUBICAL_NOCACHE=1 $HX/build/cubical --read $HX/lib/core.hypercubical \
  /path/to/engine-psx/hypercubical/physics.hypercubical \
  /path/to/engine-psx/hypercubical/linecast.hypercubical
```

the last line reads `N passed, 0 failed`. the core alone is 189 definitions, so the rest are
these files. the sweeps make this take about 1.5 minutes. the proof was checked with the
hyperactivity toolchain, and its output is in `PROOF.txt`.

## the c harness behind `ground-step-agrees-with-c`

```c
/* the expressions of src/player.c 1038-1133 over plain ints; prints vz vx vy lock detach */
#include <stdio.h>
#include <stdlib.h>
typedef struct { int x_accel,x_decel,x_friction,x_top_spd,x_max_spd,x_slope_min_spd,x_slope_normal,x_max_slip_spd; } C;
static C c={0xc0,0x800,0xc0,0x6000,0x10000,0xd0,0x200,0x2800};
enum{R,L,N};
int main(int argc,char**argv){
  int pad=atoi(argv[1]),angle=atoi(argv[2]),sn=atoi(argv[3]),cs=atoi(argv[4]),vz=atoi(argv[5]);
  int lock=0,grnd=1;
  if(pad==R){ if(vz<0) vz+=c.x_decel; else { if(vz<c.x_top_spd) vz+=c.x_accel; } }
  else if(pad==L){ if(vz>0) vz-=c.x_decel; else { if(vz>-c.x_top_spd) vz-=c.x_accel; } }
  else { vz -= (vz>0 ? c.x_friction : -c.x_friction); if(abs(vz)<=c.x_friction) vz=0; }
  if(abs(vz)>=c.x_slope_min_spd) vz -= (c.x_slope_normal*sn)>>12;
  if((abs(vz)<c.x_max_slip_spd)&&((angle>=0x18e)&&(angle<=0xe7d))){
    lock=1; if((angle>=0x311)&&(angle<=0xd05)) grnd=0;
    if(angle<0x0800) vz-=0x0800; else vz+=0x0800; }
  if(vz>c.x_max_spd) vz=c.x_max_spd; else if(vz<-c.x_max_spd) vz=-c.x_max_spd;
  printf("%u %u %u %d %d\n",(unsigned)vz,(unsigned)((vz*cs)>>12),(unsigned)((vz*-sn)>>12),lock,!grnd);
}
```

## license

these files are under the mozilla public license 2.0, as the rest of engine-psx (`LICENSE.txt`).
