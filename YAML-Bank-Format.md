The YAML bank format is very similar to SEQ64-compatible XML files, but is more human readable and easily edited.

## Bankmeta Structure
The `bankmeta` structure is as follows:
```yaml
# The top level field must be present in the main bank's YAML
bankmeta:
  # The fields below can safely be left out
  audiobank offset: 0         # default is 0
  size: 0                     # default is 0
  storage medium: MEDIUM_CART # default is 2
  sequence player: BGM        # default is 2
  audiotable id: 1            # default is 1
  soundfont id: DEFAULT       # default is 255
  NUM_EFFECTS: 0              # default is 0

  # The fields below must be present
  NUM_INSTRUMENTS: 16
  NUM_DRUMS: 64
```

Certain field's values, like `sample medium` and `sequence player`, can use specific string values that map to their enumerator in the corresponding enum in `Enums.py`.

## Bank Structure
The `bank` structure is as follows:
```yaml
# The top level field must be present in the main banks YAML
bank:
  instrument list:
    0: 0 # The index of the instrument in the "instruments" field's list
    1: 1
    2: 2
    3: 3
    4: 4
    5: 5
    6: 6
    7: 7
    8: 8
    # Empty indices can be left out without issue!
    10: 9
    11: 10
    12: 11
    13: 12
    14: 13
    15: 14

  drum list:
    0: 0
    # Pretend there are 62 more drum indices here
    63: 63

  instruments:
    - &piccolo # You can reuse data with anchors...
      name: Piccolo
      relocated: false # This is a boolean, it can resolve to 0 or 1!
      key region low: 0
      key region high: 127
      decay index: 239
      envelope:
        index: 0 # This is nested for clarity!
      samples:
        # For instruments, you can leave out unused instruments, but you should always have at least one instrument!
        prim sample:
          index: 0
          tuning: 0.33371

    - <<: *piccolo # And the data can be merged into the new entry with an alias!
      name: Vegeta # You can overwrite certain fields with new data too!
      samples:
        low sample:
          index: -1 # Set to -1 or ~ (null) if it doesn't point to anything!
          tuning: 0.0
        prim sample:
          tuning: 0.16685 # It's an octave too high, most people forget that...
        high sample:
          index: ~
          tuning: 0.0

  drums:
    - name: Concert Bass Drum
      decay index: 242
      pan: 18
      relocated: false
      sample: # Drums have a single sample, and it's required!
        index: 1
        tuning: 0.38585
      envelope:
        index: 0

  envelopes:
    - name: Example Envelope # You can give envelopes names for clarity!
      points: # Points is an array of time/opcode and amplitude/argument pairs, they can be as long as you want them!
        - [2, 32700]
        - [1, 32700]
        - [540, 16535]
        - [1, 0]
        - [ADSR_HANG, 0] # You can use the opcodes instead of the integer numbers!

  samples:
    - name: Piccolo Sample
      bitfield: # The first part of a sample is the bitfield!
        unk_0: 0
        codec: CODEC_ADPCM # You can use enum values!
        medium: MEDIUM_RAM
        cached: True
        relocated: False
        size: 18054 # The size of the audio sample is the last 24 bits!
      audiotable offset: 2646016
      loopbook: # Again, indices are nested for clarity.
        index: 0
      codebook:
        index: 0
    - name: Concert Bass Drum Sample
      bitfield:
        unk_0: 0
        codec: CODEC_ADPCM
        medium: MEDIUM_RAM
        cached: true
        relocated: false
        size: 19864
      audiotable offset: 33574296
      loopbook:
        index: 0
      codebook:
        index: 0

  loopbooks:
    - name: Piccolo Loop
      loop start: 30397
      loop end: 32069
      loop count: -1 # -1 is infinite, can only be 0 or -1!
      total samples: 32096
      
      # Predictors isn't present if loop count is 0!
      # Loopbooks have a single predictor array of 16 values, flow style works best for them!
      predictors: [  17321,  15764,   9618,   1017, -4137, -7260, -12642, -18957,
                    -21044, -18861, -16008, -15063, -9455,  -224,   5274,   6446  ]

  codebooks:
    - name: Piccolo Book
      order: 2 # This should always be 2!
      NUM_PREDICTORS: 2
      predictors: # Codebooks have more than one predictor, so they're a list in lists!
        - [ 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0 ] # Flow style works best for the actual predictors!
        - [ 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0 ]
```

The YAML data is much easier to read and edit. It's also great for reusing data since all you need is an anchor and an alias, then only overwriting the data that you need to!