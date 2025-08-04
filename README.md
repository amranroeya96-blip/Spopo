CASA
# 01. Casablanca reverse-assembly ad

metadata:

  prompt_name: "Casablanca City Dissolve"

  base_style: "cinematic, photorealistic, 4K"

  aspect_ratio: "16:9"


  # Starting frame (matches the reference photo)

  city_description: |

    The golden-pink sunset courtyard of the Hassan II Mosque, viewed through

    ornate sandstone arches. Polished marble tiles mirror the sky; minaret and

    façade lights already glow. Subtle sea mist hangs on the Atlantic horizon.


  camera_setup: "A single, fixed, wide-angle shot framed by the foreground arch. No camera motion for the entire 8-second duration."


  key_elements:

    - "Fully illuminated Hassan II Mosque with soaring minaret"

    - "Zellige-tiled shipping container stamped 'CASA' (initially hidden behind the arches)"

    - "Casablanca Art-Deco façades on both sides"

    - "Rick’s Café neon sign faintly visible far right"

    - "Casablanca tramway gliding in the distance"

    - "Palm trees flanking the courtyard"

    - "Atlantic surf sparkling on the horizon"

    - "Seagulls circling overhead"


  negative_prompts: ["no tourists", "no handheld camera shake", "no text overlays"]


timeline:

  # 00:00-00:02 — Serenity before the unravel

  - sequence: 1

    timestamp: "00:00-00:02"

    action: |

      The scene is perfectly still: warm call-to-prayer echoes drift across the courtyard;

      seagulls glide; marble tiles shine under the magenta sky.

    audio: "Soft adhan chant in the distance, gentle seabreeze."


  # 00:02-00:06 — Reverse hyper-lapse disassembly

  - sequence: 2

    timestamp: "00:02-00:06"

    action: |

      In reverse time-lapse, minaret lights flicker off, façade panels slide inward,

      arches collapse into glowing tesserae, palm fronds fold down, and every element

      zips toward a slowly materialising, zellige-tiled ‘CASA’ container that rises

      into centre frame. The tram vanishes, neon dims, gulls fade into light streaks.

    audio: |

      Reversed whooshes, tiles clacking in rapid succession, low-pitched vacuum-like

      suction as structures implode.


  # 00:06-00:07 — Containment

  - sequence: 3

    timestamp: "00:06-00:07"

    action: |

      Container doors slam shut; decorative tiles lock into place, sealing with a final

      metallic *clang*. Courtyard now empty, bathed in faint afterglow.

    audio: "Deep metallic slam, echoing boom, then hush."


  # 00:07-00:08 — Dissolve to stillness

  - sequence: 4

    timestamp: "00:07-00:08"

    action: |

      The sealed container slowly descends into the polished marble floor, leaving a

      spotless, deserted plaza under the quieting twilight.

    audio: "Sub-bass rumble fading into serene wind."

