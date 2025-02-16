MATT adds this wonderful **Tile Templates** button when you activate the tiles layer. 

![image](https://github.com/user-attachments/assets/092e755f-c2be-4fac-ad60-3de85bea61d0)

If you want to create your own Tile Templates, see the [MATT wiki](https://github.com/ironmonk88/monks-module-wiki/wiki/MATT-Tile-Templates). For general usage of MATT, there are tons of great videos on YouTube, such as the [Baileywiki Tutorials](https://www.youtube.com/playlist?list=PLbNUuLLqMgaDtCS9bUF7iSbu52anen7tx).

If you are **not** using a local Foundry install, download the trap templates here: [TrapTiles](https://github.com/devakm/gurps-traps/blob/99e6279d2e052842a7cab8eb66385eb1ad732c7d/TrapTiles.zip) and extract the zip file; skip this if you are using a local Foundry install.

To import the **Traps for GURPS Game Aid** sample Tile Templates, click to open the Tiles Directory:

![image](https://github.com/user-attachments/assets/746750c0-f91b-4f6c-b6cf-1c86f8dea82f)

Create a Placeholder

![image](https://github.com/user-attachments/assets/6b60058e-909c-43ff-8c94-591c0fd2a296)

Then right-click Placeholder and pick Import

![image](https://github.com/user-attachments/assets/018defc3-9f55-405e-a4aa-080565302cb9)

If you are **not** using a local Foundry install, navigate to where you extracted the zip file (see above). If you are using a local Foundry install, navigate to `/Data/modules/gurps-traps/scripts/TrapTiles/`

Your Placeholder will be replaced with the imported script. This Template can be dragged onto a scene and customized as needed for the scene.

These examples should be grouped in folders, but you'll have to do this yourself:

## Alchemist Fire
In addition to the typical Detection Zone, this set has an optional door trigger. If the player clicks the door from a distance, they are moved to the door (and into the detection zone). This part is optional.
- fvtt-tiledata-detecttrapsalchemistfiredoortrap01.json
- fvtt-tiledata-gmtargetsforalchemistfiredoortrap01.json
- fvtt-tiledata-moveplayertodoor01.json
- fvtt-tiledata-revealtrapstatue05.json

## Axe Trap
- fvtt-tiledata-detecttrapsaxetrap.json

## Caltrops
- fvtt-tiledata-detecttrapscaltrops.json
- fvtt-tiledata-trapeffectcaltrops.json

## Pitfall / Spike Trap
- fvtt-tiledata-detecttrapspitfall.json
- fvtt-tiledata-gmtargetsforspiketrap01.json
- fvtt-tiledata-revealspiketrap01.json
- fvtt-tiledata-spiketraprevealart.json
- fvtt-tiledata-spiketraptargets.json

## Poison Gas 
- fvtt-tiledata-detecttrapspoisoncloud02.json
- fvtt-tiledata-gmtargetsfortrapstatue02.json
- fvtt-tiledata-revealtrapstatue02.json
- fvtt-tiledata-spraysourcetrapstatue02.json

## YellowMold
- fvtt-tiledata-detecttrapsyellowmold01.json
- fvtt-tiledata-revealyellowmold01.json

Misc
- fvtt-tiledata-trapdescription.json

# Tile Placement

The two main tiles for each set (Detect and GMTargets) should overlap so the On Enter DetectTraps tile triggers after the token is already inside the manual trigger GMTargets, which will only be activated if DetectTraps fails.

![image](https://github.com/user-attachments/assets/f428e0e1-ac85-4315-a898-b416c25a49c0)

This screenshot has the normal Detect and GMTargets tiles, but also has a TrapStatue05 for the source of the spray animation, and an extra trigger on the door. The door itself triggers a small tile in the doorway. That tile has several Trigger Actions:
![image](https://github.com/user-attachments/assets/e23ac05a-15d4-4d79-b2d3-551030734bbe)

1. Give the Triggering Token owner a penalty to detect traps. This is a chat command currently but might need to be changed into a macro. The command is `/r [-5 to Detect Traps]`
![image](https://github.com/user-attachments/assets/33e85ed8-d34d-4116-8fc1-0e721ce29eef)
2. Move Triggering Token to the small tile.
![image](https://github.com/user-attachments/assets/befdd542-1ac2-4ca4-b4e3-7ab0558888da)
3. Trigger the Detect Traps tile. 
![image](https://github.com/user-attachments/assets/1a728cdb-2163-4701-8fb2-6d3ba7ddd469)







