# Asset attribution

This file summarizes the source notes currently stored beside project assets. It
is not a substitute for the original license terms. Contributors must verify that
new assets can be redistributed and must preserve any required attribution.

## Table texture

- Plywood material: <https://polyhaven.com/a/plywood>
- Local source note: `textures/plywood_2k/source.txt`

## Main-menu artwork

- Meadow background, game-mode icons and back arrow: drawn for the game as SVG
  code with Claude Code
- Play icon by berkahicon from Flaticon:
  <https://www.flaticon.com/free-icon/play-button_1709973>
- Close icon: <https://www.flaticon.com/free-icon/close_1828665>
- Owl, whose head is also the icon of the game (`icons/owl.png`): generated for the
  game with Google Gemini
- Fox, bear, rabbit, frog and hedgehog: placeholders drawn for the game as SVG
  code with Claude Code
- Local source notes: `scenes/root/main_menu/background-sources.txt`,
  `scenes/root/main_menu/icon-sources.txt` and
  `scenes/root/main_menu/mascots/source.txt`

## Card packs

- The card fronts of Animals, Baby Animals (Baby Cartoon), Baby Vehicles, Dogs,
  and Vegetables were generated for the game with Google Gemini. See the
  `source.txt` file in each pack.
- All five Appliances styles were generated for Match-o-Cards. The original
  watercolor pack supplied the first 30 subjects and their identifying features.
  The five styles also include generated illustrations of ten additional household devices.
  - [Baby Cartoon](packs/appliances_1_baby_cartoon/source.txt) · [prompts](packs/appliances_1_baby_cartoon/llm.txt)
  - [Simple Cartoon](packs/appliances_3_simple_cartoon/source.txt) · [prompts](packs/appliances_3_simple_cartoon/llm.txt)
  - [Realistic Illustration](packs/appliances_4_realistic_illustration/source.txt) · [prompts](packs/appliances_4_realistic_illustration/llm.txt)
  - [Playful Storybook](packs/appliances_5_playful_storybook/source.txt) · [prompts](packs/appliances_5_playful_storybook/llm.txt)
  - [Photo-Realistic](packs/appliances_7_photo_realistic/source.txt) · [prompts](packs/appliances_7_photo_realistic/llm.txt)
  - Original [watercolor sources](docs/assets/appliances-watercolor/source.txt) · [prompts](docs/assets/appliances-watercolor/llm.txt)
- The original [Baby Animals (Baby Cartoon)](packs/baby_animals_1_baby_cartoon)
  pack supplies the list of 68 subjects. Its original prompts are unknown. The
  three other packs use new illustrations generated for Match-o-Cards. Each
  records its sources and prompts.
  - [Simple Cartoon](packs/baby_animals_3_simple_cartoon/source.txt) · [prompts](packs/baby_animals_3_simple_cartoon/llm.txt)
  - [Realistic Illustration](packs/baby_animals_4_realistic_illustration/source.txt) · [prompts](packs/baby_animals_4_realistic_illustration/llm.txt)
  - [Playful Storybook](packs/baby_animals_5_playful_storybook/source.txt) · [prompts](packs/baby_animals_5_playful_storybook/llm.txt)
- Dog-breed naming reference:
  <https://simple.wikipedia.org/wiki/List_of_dog_breeds>
- All four Well-known dog breeds packs use the same 30 breeds from the
  2012 FCI registration table in
  [Hunderasse](https://de.wikipedia.org/w/index.php?title=Hunderasse&oldid=269919784)
  by German Wikipedia contributors ([CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)).
  The illustrations were generated for Match-o-Cards. Each pack records
  its sources and prompts.
  - [Baby Cartoon](packs/well_known_dog_breeds_1_baby_cartoon/source.txt) · [prompts](packs/well_known_dog_breeds_1_baby_cartoon/llm.txt)
  - [Simple Cartoon](packs/well_known_dog_breeds_3_simple_cartoon/source.txt) · [prompts](packs/well_known_dog_breeds_3_simple_cartoon/llm.txt)
  - [Realistic Illustration](packs/well_known_dog_breeds_4_realistic_illustration/source.txt) · [prompts](packs/well_known_dog_breeds_4_realistic_illustration/llm.txt)
  - [Playful Storybook](packs/well_known_dog_breeds_5_playful_storybook/source.txt) · [prompts](packs/well_known_dog_breeds_5_playful_storybook/llm.txt)
- Fruits uses 50 subjects selected for issue #79 from “Obst und Beeren” in
  [Bildtafel Obst und Gemüse](https://de.wikipedia.org/wiki/Bildtafel_Obst_und_Gem%C3%BCse)
  by German Wikipedia contributors ([CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)).
  The Apple and Banana in Simple Cartoon are the original Google Gemini card
  fronts. The other card fronts were generated for Match-o-Cards with OpenAI's
  built-in image generation tool.
  - [Baby Cartoon](packs/fruits_1_baby_cartoon/source.txt) · [prompts](packs/fruits_1_baby_cartoon/llm.txt)
  - [Simple Cartoon](packs/fruits_3_simple_cartoon/source.txt) · [prompts](packs/fruits_3_simple_cartoon/llm.txt)
  - [Realistic Illustration](packs/fruits_4_realistic_illustration/source.txt) · [prompts](packs/fruits_4_realistic_illustration/llm.txt)
  - [Playful Storybook](packs/fruits_5_playful_storybook/source.txt) · [prompts](packs/fruits_5_playful_storybook/llm.txt)
  - [Photo-Realistic](packs/fruits_7_photo_realistic/source.txt) · [prompts](packs/fruits_7_photo_realistic/llm.txt)
- Vegetable reference:
  <https://de.wikipedia.org/wiki/Bildtafel_Obst_und_Gem%C3%BCse>
- The 76 additional Instruments illustrations came from user-supplied PNGs
  with Azure OpenAI ImageGen provenance. The 18 original PNG card fronts also
  come from OpenAI's image generation, as far as the project owner remembers. See
  [source notes](packs/instruments/source.txt).
- Image-generation prompt notes are retained in the `llm.txt` files in the dogs,
  instruments, and vegetables packs.

Some bundled images do not yet have complete per-file provenance recorded. Do not
remove existing source or prompt notes, and add missing provenance when it becomes
known.
