# GDIM 31 Final: 2D
## Devlogs
### Milestone 1
1. A technical problem I had was with the animation clips where the jump animation wouldn't play when the cat was moving. I fixed this by adding transitions in the Cat_Animator with transitions from idle to jump and walk to jump with the condition Grounded as true.
2. Playtest 1: Your game was fun to play but some bugs I found were that the idle animation didn't play when the cat was idle and the final score wasn't calculated correctly with the rarity multipliers.
Playtest 2:
I liked playing your game and some improvements I would make is to make the items that the player needs to hit smaller as it takes up a lot of the space on the platform and there should be a background instead of one solid color.

### Milestone 2
1. A technical problem I had was that I clipped through the walls I made for the scene and the platforms were showing behind the background. I fixed it by making the tag for the walls a platform so it is treated as a solid object and changed the order in layer in the Tilemap Renderer component so it appears in front.

## Playtesting Reports
### Milestone 1
#### Report 1
I think your build is good but some changes I would make is that I would improve the background of the scene to make it look nicer and I would add more items to hit.

#### Report 2
I liked playing your game and some changes I would make is to add more items and make the UI for the item checklist a bit smaller as I think it takes up too much space.

### Milestone 2
#### Report 1
I think your game is very well done and polished and follows all of the rubric requirements. I think your kick animation should play a little faster so it looks like it has more power behind it and also there doesn't seem to be a dedicated jump animation for when the cat is jumping.

#### Report 2
I think your game is good but some problems I saw is that there is a shaking beer bottle in the middle of the screen which I don't know if it is intentional or not and that not every object that is in the checklist UI is there in the scene.

## Open-Source Assets
- [Interior sprites](https://rcpstd.itch.io/interior-tileset-asset-pack-16x16)
- [Ninja cat sprites](https://opengameart.org/content/cat-fighter-sprite-sheet)
- [Food sprites](https://ghostpixxells.itch.io/pixelfood)
- [More food and item sprites](https://ipixl.itch.io/pixel-art-items-part-1)
