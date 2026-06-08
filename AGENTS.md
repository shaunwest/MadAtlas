# AGENTS.md

Guidance for AI agents and collaborators working in this repository.

## Project Purpose

This repo is the central creative archive for **Mad Atlas**, an all-ages globe-trotting adventure IP. It is used to collect, organize, and develop ideas, inspiration, visual references, concepts, lore, character notes, artifact ideas, locations, format explorations, and the related game project.

Treat the repo root as a living creative bible and asset library. Treat `MadAtlasGame/` as the implementation workspace for the game adaptation.

## Source Of Truth

- Start with `MAD_ATLAS_DESIGN_DOC.md` before making creative additions.
- Preserve the core premise: teen adventurers, hidden histories, artifact hunts, tech-meets-folklore, bright action, comedy, mystery, and real emotional stakes.
- Keep the tone energetic, stylish, adventurous, funny, mythic, kinetic, sincere, colorful, and mysterious.
- When adding new ideas, prefer concepts that strengthen the existing creative pillars instead of expanding the IP in unrelated directions.

## Creative Guardrails

- Keep the property all-ages and adventure-forward.
- The heroes should feel young, capable, messy, funny, and emotionally honest.
- Adults can matter, but they should not solve the main dramatic problems for the teen cast.
- Artifacts should be specific: tied to a place, mythic identity, rule, temptation, puzzle, and moral choice.
- Locations should begin from recognizable real-world inspiration, then reveal a hidden fantastical layer.
- Technology should feel toyetic, modular, readable, and useful for combat, traversal, puzzles, and comedy.
- Avoid making the world grim, cynical, militarized, or adult-espionage focused.
- Avoid generic treasure, generic magic, and generic sci-fi. Mad Atlas works best when myth, place, character, and gadget logic collide.

## Repository Structure

Current structure:

- `MAD_ATLAS_DESIGN_DOC.md` - main creative design document and current canon reference.
- `concepts/` - generated or commissioned concept art for Mad Atlas-specific ideas.
- `inspiration/` - reference images and mood material.
- `inspiration/games/` - external game-specific visual and design references, not game project assets.
- `MadAtlasGame/` - C# MonoGame project for the playable Mad Atlas game.

When adding files:

- Put Mad Atlas-specific finished or exploratory visuals in `concepts/`.
- Put external reference and mood images in `inspiration/`.
- Put game feel, UI, mechanics, or platformer/action references in `inspiration/games/`.
- Put all game code, game-specific content pipeline files, build files, runtime assets, sprites, tilesets, audio, fonts, maps, and other playable-game content inside `MadAtlasGame/`.
- Do not put game implementation assets at the repo root. The top-level art folders are only for concept art and inspiration/reference art.
- Use descriptive filenames that identify the subject, not vague names like `image1.png`.
- Prefer Markdown documents for lore, pitch, episode, artifact, character, and location notes.

## Game Project Boundary

`MadAtlasGame/` has its own `AGENTS.md`. When working inside that folder, follow the nested instructions first for C#, MonoGame, architecture, rendering, maps, and development workflow.

Use the root-level creative materials to guide game decisions:

- Game mechanics should reinforce the Mad Atlas fantasy of artifact hunting, exploration, modular gadget use, teamwork, hidden-world reveals, and bright action.
- Game levels should draw from the location formula in `MAD_ATLAS_DESIGN_DOC.md`: recognizable entry point, local mystery, hidden fantastical layer, unique artifact rule, and action set piece.
- Game assets and prototypes should preserve the all-ages tone and readable cartoon/anime/Capcom-inspired visual direction.
- New game-only inventions should be marked as game concepts until they are promoted into broader IP canon.
- If a code change implies a lore, character, artifact, or worldbuilding decision, either connect it to the design doc or add a short note explaining the creative assumption.

## Writing And Organization

- Use clear headings and compact notes. This repo should be easy to scan.
- If an idea is provisional, mark it as a working option rather than established canon.
- Keep name lists, open questions, and discarded alternatives visible when they are useful for development.
- When expanding the design doc, preserve its existing structure and voice.
- When creating new docs, include enough context that someone can understand the idea without opening every other file.

## Visual Direction

Mad Atlas visuals should lean toward:

- After-school action cartoon readability.
- Anime-influenced expression, posing, and speed.
- Capcom-like silhouettes, bold colors, modular gadgets, and boss-like villains.
- Modern fashion mixed with exaggerated adventure gear.
- Vehicles and tools that feel sleek, collectible, and iconic.

For new visual concepts, prioritize clear silhouettes, readable color blocking, expressive poses, and strong toyetic design language.

## Continuity Notes

Important current working elements:

- Main vehicle: a Nautilus-like submarine with a quadcopter and mini-sub.
- Signature tool: a modular non-lethal launcher with freeze, bubble, tracker, grapple, pulse, magnet, and light modules.
- Team composition: restless teen adventurer, tech-genius female lead, anthropomorphic marmot comic relief, and AI drone.
- Villain direction: secretive collectors, artifact hunters, and organizations who want to own or control the hidden map of the world.
- Structure: artifact-of-the-week adventures with an overarching story.

## Agent Workflow

Before editing:

- Read the relevant section of `MAD_ATLAS_DESIGN_DOC.md`.
- Check whether a new idea belongs in the main design doc or in a separate focused note.
- Avoid overwriting existing images or removing references unless explicitly asked.

When adding creative material:

- State whether additions are canon, proposed, or exploratory.
- Tie new artifacts to location, rule, temptation, challenge, and consequence.
- Tie new locations to modern entry point, hidden layer, local texture, artifact rule, and set piece.
- Tie new characters to role, fantasy, traits, conflict, and function in the ensemble.

When adding visual assets:

- Keep originals intact.
- Do not rename or delete existing references without explicit permission.
- Add short notes or filenames that make the reference purpose clear when possible.

## Quality Bar

Good additions should make Mad Atlas feel more:

- Playable
- Watchable
- Collectible
- Emotionally grounded
- Visually readable
- Specific to place and myth
- Full of wonder without losing stakes

If an idea could fit any adventure franchise, sharpen it until it feels like Mad Atlas.
