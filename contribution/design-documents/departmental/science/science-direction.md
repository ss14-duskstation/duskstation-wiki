> The focus of this document is on identifying the issues with the current implementation of Science, and creating a foundation that any fixes, refactors, and new content can be built on in the conceptual and design stages.

Science is one of our more popular departments. It has two engaging gameplay loops in Anomalies and Artifacts, the latter of which has received a lot of love recently.
However, it is saddled with a handful of flaws and design decisions that have resulted in an unhealthy antagging location, a failure in one of its core design ideas, and a large amount of shackles and obstructions to expanding its gameplay.

After contemplating it for a while, investigating some thoughts from other servers, researching ss13, and chatting with some folks, I decided to try and paint a potential future for what Science could be.

# Science as it is Now
Unlike a job like Chef or Paramedic, where the gameplay is either non-existent or unfun, Science does exist and science is pretty fun! However, this has not stopped it from having an unhealthy antagonist situation, nor has it prevented it from having an issue with isolation and low cross-departmental action.

## The Good
Anomalies are the best example and implementation of Crew-Crew friction in the entire game. They are destructive, dangerous, and incredibly useful. The points gained from Anomalies makes it possible to stomach the friction they put up, and they are designed in a way where clever Scientists are capable of mitigating their worst issues. All of this allows Anomalies to take the stress off Antagonists as the sole source of friction in a round, creating an overall more healthy game.

Artifacts are a very satisfying mechanic set to interact with, especially with all the tweaks we have made to them. It feels the most like running experiments, trying to understand things, and getting in the muck of it all. The ability to prepare for a node but without fully knowing what it will do is amazing, the tools available to make the process more intriguing are fantastic, and the new intuitive UI for natural artifacts is a god-send.

## The Bad
Once all research has been completed, there is no remaining reason to engage with the Science gameplay loops. There is no longer a reason to keep an Anomaly alive and no longer any major reason to keep interacting with Artifacts. As a result, Scientists will frequently become Passengers in effect.

Its really easy to engage with Artifacts in an isolating fashion. Artifact Chambers are often nested far away from the front of Science to prevent accidental activations and collateral damage, but this means Xenoarchaeologists have a harder time seeing and engaging with people walking to and by the science department. On top of that, despite a lot of artifact triggers being designed to force Scientists to interact with other departments, frequently the chambers will be mapped with a lot of the tools needed to complete these harder nodes.

Anomaly Infections provide no upside to their hosts. They are frequently only a danger, and are frequently killed on sight. This aspect of Anomaly gameplay is one of the more interesting ones, as an Anomaly Infection cannot be fully mitigated, so its a shame to see them killed more than they're kept.

With all of Science being oriented around generating Research Points, it becomes incredibly difficult to explore any further design space around Science, such as Xenobio and Cytology from SS13. As point-pacing is in effect a delicate balance, adding any new sections to Science would likely require nerfing the existing aspects or raising the price of technologies across the board, which each have implications to the satisfaction of the other gameplay loops and the usefulness of existing supplementaries such as research point disks and tech unlock disks.

## The Ugly
Science on a fundamental level does not do distribution. Yes, Salvagers are likely to receive modkits and mass scanners and ore bags and the industrial ore processor, but frankly that is an outlier. Janitors do not get the advanced mop, Engineers don't get advanced tools, Medical do not get advanced jet injectors or bluespace beakers, and bluespace cargo pads are extremely rare.
On top of that, Science will usually save researching Armory and Civilian to the very last. I find that Industrial is focused first, sometimes with a small dip into Experimental if the science team that day wants any personal upgrades first, and both of them reach Tier 3 before the other two tracks are even touched. This results in it being incredibly hard to justify adding any techs to anything but Industrial and Experimental, as its frustrating for your hard work to never be used by anyone.

On a fundamental level, the R&D console is deeply deeply flawed. It takes the design language of Stellaris, with random technologies presented in different fields, but does not take the underlying reason why. In Stellaris you have different resources for each scientific field, and the technologies shown to you are heavily influenced by the technologies you've already researched and how you've impacted the game. Because SS14 only has one research resource, all four fields fundamentally cannot be given equal attention in a round, given that the researches you are allowed to unlock are completely and utterly random. To get the highly sought after techs, like the Tier 2 techs "Advanced Tools" and "Mass Excavation", you first have to get the needed amount of Tier 1 techs and then cycle technologies. This usually leads in a Scientist ping-ponging between spamming Industrial techs to progress the tier and spamming Experimental techs to get the useful self-upgrades in there.
On top of that, it is impossible to strategize and plan your tech route throughout a round. If the musician comes to you and asks for the DAW board, you have no real way of estimating when it will be researched. If the janitor decides to ask you for an advanced mop, it is just as likely for you to get it in 30 seconds as it is for you to get it right before evac. This heavily dissuades the crew from asking Science for anything, as the answer is usually a shrug.

Given, then, that there is no incentive to do distribution, the odds of asking Science and having your request fulfilled being low, and trying to cater to the crew actively impedes a scientists ability to research what they want or need for their shift, it is no wonder why distribution only occurs under the strong influence of server culture.

On top of all that, currently Science is one of the strongest departments for non-DAGD antagonists. They have access to every single upgrade available to the crew, such as Jumpboots, Jaws of Life, and breaching tools like the Ultralight Pickaxe. They also have access to whatever effects Artifacts can grant them, such as elevated move speed and Omnizine buckets. They also have access to items with little use outside of antaggery, such as the Harmpack and Welding Gas Mask. This all goes doubly for a Syndicate Agent who is able to emag the lathes to be able to produce as much ammo as they want, especially after Salvage has ensured that the Science department is well fed with materials. Mechanically, any Antag that finds themselves working in Science is incredibly incentivized to hunker down, research for an hour, and then emerge outgearing and outspeeding Security. There is only so much mechanical incentive that rules and expectations can keep at bay.
While departmental expression in antagonism is a good thing, Antagonists should use their unique tools to their advantage, its a serious issue just how many tools of high strength Science has access to, and how much it pushes Science Antagonists to not engage with the round for an extended period to use their unique departmental tools.

# What Science Should Aim to Be
It's all well and good to dissect Science and then leave it on the operating table, but just figuring out whats wrong won't magically solve it. Instead, we have to turn all of the previous section into a series of guiding principles; a new foundation from which to build Science going forward.

- It should be possible to strategize Research, and identify roughly when a certain technology can be unlocked
- It should not be possible to make an optimal round-to-round pathway for research that can be fully replicated every time
- Research in and of itself should feel like something Scientists have active agency in the progression of
- The tools, structures, and equipment Science has access to that noticeably benifit Antagonist gameplay should have a reasonable justification for Science to access
- All Science subdepartments should be discouraged from hunkering down away from other departments and players
- Science subdepartments should be able to stand on their own merit and not be centrally organized around Research Points
  - Science subdepartments should provide some benefit to the station as a whole
  - The crew should want Science to continue engaging with subdepartments even if Research is complete
  - The crew should be happy that Science is engaging with their subdepartments even if it causes crew-crew friction
- Science subdepartments should thematically fit into "Research", "Development", "Experimentation", or "Applied Science"
- Science subdepartments should ideally be deep enough to allow for emergent gameplay
  - Depth should not come from cheap obfuscation. Any obfuscation should feel intentional and engaging
  - Depth should not prevent in-round learning
- Science subdepartments should feel fun to engage with, not just fun to get the rewards from
- It should be feasible to add more Science subdepartments when considering balance
- The "Development" part of Science should predominantely benefit the station
- The "Development" part of Science should still aim to perform some form of Distribution, and this should be intuitive, replicable, and the natural result of the mechanics in the department
- The crew should reliably be able to reap the rewards of Science's Research

## Research
The Research system should be replaced with a tree, inspired by the Frontier UI. In the tree you should be able to see what technologies exist, what they cost, and what their prerequisites are. The tree should not look the same from round-to-round. Technologies should be randomly placed along the tree with random prerequisites. The prerequisite options should be defined in yaml, and technologies that should logically require a specific technology should have that defined as either a required prerequisite or a weighted optional prerequisite. Technology tiers could still be respected.

An optional extension of Research could be to take inspiration from the Experi-Sci system from ss13, whereby some research options are either locked behind or have optional discounts coming from experiments. Experiments TgStation ss13 can include:
- Scanning a plant with specific rare mutations
- Scanning a mech at a certain damage threshold
- Scanning an upgraded machine
- Scanning a random craftable structure from a random material, such as a Meat Chair
- Scanning a chemical that requires a decently skilled Chemist to make

Research options should also not be limited to just unlocking lathe recipes. In ss13, some research options added a passive buff to specific surgeries. Passive buffs like this should be considered, such as station-wide lathe speed buffs, SMES capacity buffs, and potentially other more involved or complex buffs.

## Artifacts
Artifacts should contain nodes that the crew want to utilize. While currently, even if one such node is found, it is difficult if not impossible for the crew to use that artifact safety. This limits the design space of what an artifact node can do.

First, a method must be devised to refine artifacts into a form that can be reliably handed to crew. These do not have to be 100% safe, but the dangers should not be "accidentally trigger a dangerous node" such as Stationwide Destruction. Then, more nodes should be added that can be handed out to the crew, such as an artifact node that waters plants or speeds up their growth.

Finally, once a structure has been established to allow artifacts to exist on their own, they should no longer give points per node completed. Instead, points should only be given out on non-repeatable milestones, such as first time reaching a certain depth, first time completing an artifact, etc.

## Anomalies
Anomalies should retain their best elements such as their natural danger, positive example of crew-crew friction, and visible and often lasting changes to the composition of the station. However, Anomalies will need some form of benefit for being alive assuming they are no longer passive point generators. If that is a case, a new use will need to be found for anomaly vessels. Being Anomaly Infected should come with bonuses, and not just the downsides. Anomaly cores should also gain a use. Anomalies will also need an incentive structure for risky severity management and for keeping them alive for the long term.