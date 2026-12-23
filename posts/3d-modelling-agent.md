+++
title = "How I didn't learn 3D Modelling"
description = "Use AI to do your 3D modelling for you"
tags = ["3D Printing"]
date = 2026-12-21
+++

I recently got myself a 3D printer. Hooray! This is a purchase I've been on the fence with for a long time. But it turned out to be quite a lot of fun finding models and printing a bunch of different things from MakerWorld. However once the initial wonder had worn off I found myself finding more and more often that the models on MakerWorld are just slightly off. They're very close to what I need but not quite right. Sometimes I couldn't even find models for the things that I had in mind.

This is typically where most people would turn towards FreeCAD or Blender and go through YouTube tutorials to learn to how make basic 3D models. I gave that an honest shot. I tried out [Shapr3D](https://www.shapr3d.com). Big kudos to them because they really make 3D modelling intuitive and pretty simple. I went through their tutorials to learn the basics and even made a few models myself. Wrapping your head around constraints and making sure that everything is anchored to something takes a bit of getting used to but it's just part of the process.

What turned me off of that path is how tedious the whole process is, both with a pencil on a tablet or with a mouse or trackpad. Not only that but Shapr3D is pretty pricey. I don't really want to pay $15-20 per month for a hobby. There are other free alternatives but didn't get around to trying them> This is mostly because I assume they would be just as, if not more tedious to use. By all accounts Shapr3D is as intuitive and hassle free as it gets. It's a very polished product so I I'm not sure open source alternatives would beat a paid product here.

One day as I was riding the subway to work I had an idea. What if I could set up one of the open source or free CAD apps with an MCP server, connect it to an agent and have it drive the workflow? After mulling on this a bit, slowly all the pieces started coming together. I have a homelab server that I can keep this running on and always available. I already have a Claude subscription so I could have an agent always running on the server and available through remote control. I could theoretically even do all of this through my phone if I wanted to. If it can act as a SME on a multitude of subjects, surely it can tackle 3D modelling and would be much faster at it than me. 

And so I got to work.
## The research
I explored a number of different options. First I looked at MCP support in Blender and FreeCAD as well as a few other apps. This exists, for some even officially. However the crux is running it in headless mode on a server. Since this will be used by an agent, we don't need the overhead of a UI, outside of rendering the models for preview. I found ready-to-use docker images for both [Blender](https://docs.linuxserver.io/images/docker-blender/) and [FreeCAD](https://docs.linuxserver.io/images/docker-freecad/), however these don't have a headless mode. They're heavy images that stream the UI of the app into a browser. They're a bit clunky and are way too heavy for what I actually need, which is making simple shapes for 3D printing. I don't need lighting, model rigging or rendering complex scenes, the scope of my work is pretty limited.

That is how I landed on [build123d](https://github.com/gumyr/build123d). A small python CAD library. It is very lightweight, easy for an LLM to interact with and has all the functionality that I need. Namely importing and exporting models in different 3d printing related formats, supporting basic modelling operations and the ability to render and preview a model from any angle as well as x-ray or cross-section views. It is perfect for my needs. There's even an [MCP](https://github.com/pzfreo/build123d-mcp) for it already which exposes all of these features.

Initially I planned to have the LLM generate photos of the model it was working on from various angles and post those in the session for me to review the results. It still does that and that works well enough, however I found that to be quite limited. I started looking into 3D model viewers and landed on [Online 3D Viewer](https://github.com/kovacsv/Online3DViewer). A small project with pretty much all the features that I need. It supports all the file formats that I would ever work with, has a reactive UI for both mobile and desktop, allows me to download the viewed models and even has a measuring tool to make sure the dimensions are right (albeit this one is desktop only). The only missing feature is an X-ray view for more complex parts, but that's not a hard requirement for the time being. I can find other online tools for that when I need them.
## The workflow
I'll spare you the details of the iterative process of setting this up, although it was surprisingly smooth. I set up a git repo on the homelab called `models`. The repo has a simple `README.md`, a `CLAUDE.md` with instructions for agents on how to work within it and a `parts` folder. Each subfolder within `parts` is a 3D model or a collection of related 3D models that an agent works on. 

Inside each of these parts subfolders the structure is this:
- An `inputs` folder which contains any input files. These are optional and can be either existing STL or STEP files that I'd like modified. Alternatively I provide drawings or blueprints of brand new parts that I'd like made.
- A python script(s) for making the actual model using the `build123d` library. 
- An `outputs` folder which contains the modified or created model(s), usually in STL and STEP formats, as well as any images the model creates to verify or show its work.
- A README which contains a brief description of the part, as well as links to the online viewer, which is only accessible on my local LAN. This is mostly for documentation and easier access if I ever need it.

The repo is set up in such a way that a human rarely needs to actually work in it or touch it directly. It is mostly just a holding ground for the agents' data. A simple workspace. The agents commit and push all their work automatically whenever they make significant changes there. They are also instructed to update the CLAUDE.md when they find something that might simplify the work in the future or run into any gotchas. The main reason I made it a git repo is just so I can revert things and have version control in case I need it.

The workflow is as follows. If I find a model that I like but just need to tweak it a little, I point Claude at it and provide an explanation of what the model is, what it's for and what I want to change in it. If it is a STEP file then it should be able to just work with it. If it's an STL file, those are typically non-editable meshes so I tell to recreate it perfectly in the script first, before making any edits. It's able to compare what it has in the script vs the original model so it can use that to verify its work and usually get almost perfectly close, although for more complex models this can take awhile.

If I want a brand new model I can usually just describe what I need with words. If it's something more complicated I will draw a rough blueprint with measurements and upload that, potentially with pictures of where and what I plan to use this model for and explain the model in as much detail as I can. I find it useful to label some parts of the model in the blueprint to make the explanation easier.

If your 3d printed model is meant to work with other models or objects, feeding those in also helps greatly as the agent is able to do test fits and make sure everything works well before printing anything.

During the process the LLM will write a python script that creates the model. When I create the agent's session it will launch a new Docker instance with build123d and its MCP server packaged in and use it to actually execute the script and produce artifacts, whether those are image renders or STL/STEP outputs. It will use the image renders to verify its work while it's creating the model and once it is ready it will give me a summary of what it accomplished, a few render images along with a link to the 3D model viewer of what it just made.
## Skills
For my own personal coding projects and at work I've rarely had the need to create skills. However I've made a number of skills for this agent and I've found them extremely useful here.

One skills I set up was to automated model imports. When I first set this up, anytime I wanted to change an existing model, I'd have to download the STLs and upload them to the Claude session along with a description. I've since written some scripts which are able to parse a direct Printables or MakerWorld link and download the model automatically. This simplifies the process by quite a bit. MakerWorld was a bit annoying to set up as they need an authenticated session to allow downloads, but I was able to set up a way for me to log in and refresh an auth token without involving Claude in the process. The script just reads the token from the environment. 

Other skills were around modelling. The 3d printing community seems to have developed a number of patterns that they seem to really like. These include [Gridfinity](https://gridfinity.xyz), [HSW](https://www.printables.com/model/152592-honeycomb-storage-wall), [Skadis](https://makerworld.com/en/search?keyword=IKEA%20Skadis) and a few others. In short, these are patterns of modular models that work together. Usually by having a common base and attachments that go onto it. My most useful skills are around this idea. I made a skill that describes what a Skadis board is, what it looks like and what a hook attachment for it should be like. It even has python snippets for generating the boards of any size for test fits and the hooks for use with other models. I did the same for HSW and intend to make a skill for Gridfinity as well.

This is great because I don't need to describe these patterns every time I need something. I can just describe an accessory I need and say "this is for a skadis board" and it knows exactly what to do and how test it to make sure that it works correctly. It knows where to place the hooks and how much spacing should be between them. This makes designing standard pattern parts much easier.

Unrelated to skills I've also had it do some research for me on supports and overhangs as well as ideal print directions and document that in the CLAUDE.md file so it can take that into account when designing parts and exporting STLs. So far the STLs have mostly always been oriented correctly and overhangs have not been too much of a problem. It takes supports into account and designs parts in such a way so as to avoid them unless you tell it not to.
## The results
I've been using this for various things for the past 3-4 months as of writing this. It works surprisingly well. I was able to both modify existing models as well as make new ones. You will still be limited by what you can imagine in your head and draw/explain to the model and it will still be up to you to get all the measurements correct. However barring that, the iterative process for the 3d models is extremely fast now, especially since you can just view and measure them in the 3D web viewer. If you tell the LLM which measurements you really care about, it will make sure to get those precise.

Here are some examples of what I've been able to make with this. I will show the final results of each print at the end of each section.

### Couch Armrest Organizer
I found [this awesome system](https://makerworld.com/en/models/874354-couch-sofa-armrest-organizer-customizable-hsw?appSharePlatform=more#profileId-826832) for an organizer that sits on the arm of a couch. I have a few things around there and this seemed like a great idea to get this more organized and useful. Some of the parts I wanted worked out of the box however the cup holder was too small for most of my mugs. I also wanted to mount my MagSafe charger on to it, for which there was no models available. You'll notice that this uses HSW walls, however I worked on this this before I made my skills so I wasn't able to use them here yet.

First the cupholder, the original model was not wide enough and had an odd shape. I just wanted a simple cylinder with a cut-out that would fit any of my mugs. The original model looked like this 

![Original cup holder](/assets/img/2026-10-24-3d-modelling-agent/cup-holder-original.png)

My modified model, after a couple of iterations before printing turned out like so.

![Modified cup holder](/assets/img/2026-10-24-3d-modelling-agent/cup-holder-modified.png)

I gave the LLM the original STL and described that changes I'd like to see. It recreated it and applied the changes and I iterated on those changes a bit, as I went. The center hole is a decorative carry-over from the original while the 4 holes surrounding it are meant for screws to go into a separate hexagonal part that fits into a honeycomb-like surface. After printing I found that the spacing of the mounting holes got a little messed up and didn't properly align with the honeycomb surface. I didn't want to waste more time printing so after a bit of fiddling I was able to make it work with just two hexagonal mounts. This could have been avoided with the HSW skill, but like I said, I didn't have that at the time. This first test was a pilot and I still count it as a success.

Next I wanted a holder for the MagSafe charger. This one was a net new model, however it was also a pretty simple model. I measured the dimensions of the charger puck as well as the width of the cable that sticks out of it and gave all of that to the agent. I told it to use the same principle as the cup holder. That being a simple cylinder with a cutout on the side for the cable and a screw hole in the center for the hexagonal mount. This one was surprisingly a one shot. The only problem was my screws were not exactly the right size, but it still worked despite that.

Finally, I wanted some cable clips to hold my charging cables. I found [this great model](https://makerworld.com/en/models/2471689-hsw-dowell-cable-holder-clip-magnetic-and-fix?appSharePlatform=more#profileId-2713859) which would have worked perfectly for me, except my cables were slightly thicker than what the model could accommodate so after printing it I found that it didn't work for me. I measured my cable widths, fed the 3d models and measurements to the agent and told it what to modify and how. This one did take a few printing iterations but the models are small so it was fast and cheap.

I'm very pleased with final result. You can see all three models in action here.

![Modified cup holder](/assets/img/2026-10-24-3d-modelling-agent/armrest-final.png)

### Tablet holder

Next I wanted to make something a little more complicated. Me and my dad play in a music band. He plays keys and I play guitar. He keeps his keyboard in a custom made wooden box so he can easily carry it around between gigs and rehearsals. He wanted a tablet holder that could rest on the wall of the box so he can look at his scores more easily. 

This is where I wanted to try a new approach. I drew some blueprints with measurements and fed all of these along with descriptions to the modelling agents. At first, it missed a bunch of things and the first output was quite off the mark. However after some refining and having to point out the missing pieces, it was able to produce the model that I wanted.

This is what the blueprints looked like

![blueprint-1](/assets/img/2026-10-24-3d-modelling-agent/blueprint-1.png)
![blueprint-1](/assets/img/2026-10-24-3d-modelling-agent/blueprint-2.png)
![blueprint-1](/assets/img/2026-10-24-3d-modelling-agent/blueprint-3.png)

And here's the printed result in action. 

![table-stand-1](/assets/img/2026-10-24-3d-modelling-agent/tablet-stand-1.jpeg)

![table-stand-1](/assets/img/2026-10-24-3d-modelling-agent/tablet-stand-2.jpeg)
### Laptop stand
Likewise I needed a similar stand for my laptop since I have all of my effects routed through it. I carry an expression pedal with an audio interface in a wooden box that I've made. However when I'm at rehearsal or on stage I don't have any proper place to put my laptop on. For the longest time I've wanted to design a stand that I could place on top of the box when it is open. I also wanted to be able to fold it or take it apart and fit in the box so I can carry it with me easily.

This is where the HSW skill came in handy. I measured my laptop size and created and HSW board which would act as the surface on which the laptop would rest. I then also created modular pegs that I could put together into a leg and click into the board. This would allow me to make the legs' length adjustable. The board itself was too large for my print bed so I had to split it in half along the hex pattern and print some coonectors to hold it together. I also designed a part that would attach to the bottom of the board and have a rotating lip on the bottom which can wrap around one of the walls of my box. That way I can have the laptop partially on top of the box and not worry where to place the legs inside the box. The real estate in there is quite limited. Lastly I designed some borders that attach to the sides of the surface to keep the laptop from accidentally sliding off of it.

This was surprisingly a very straightforward process. I had to iterate on the designs a little but this was all done before printing. The borders came out a bit tight after a test print but everything else, including the rotating box wall lip worked on first try and I'm very happy with the result. 

This is the only part where I measured token usage out of interest. I don't have precise stats in terms of token count or a dollar amount. I have a Claude Code Pro subscription and this whole session took about 25% of my 5 hour token window usage. The whole design process from start to finish, not including print times took around 2 hours. This was all done using Sonnet 5.5 on medium effort. Below are some photos of the print. 

This is what it looks like disassembled:

![laptop-stand-1](/assets/img/2026-10-24-3d-modelling-agent/laptop-stand-1.jpeg)

This is that rotating leg that sits on the box wall I was talking about earlier:

![laptop-stand-1](/assets/img/2026-10-24-3d-modelling-agent/laptop-stand-3.gif)

This is how it's installed on the box:

![laptop-stand-1](/assets/img/2026-10-24-3d-modelling-agent/laptop-stand-2.jpeg)

The whole set up, fully assembled:
![laptop-stand-1](/assets/img/2026-10-24-3d-modelling-agent/laptop-stand-4.jpeg)

![laptop-stand-1](/assets/img/2026-10-24-3d-modelling-agent/laptop-stand-5.jpeg)
## MIDI Foot Switch Enclosure
One of the last parts I've made with this was an enclosure for a custom MIDI foot switch. This is a pretty simple model in theory but what was interesting about this one was the technique I chose to use while making it. Instead of drawing a blueprint or taking any measurements, this time I found 3d models of the electronic parts that I planned to use and simply fed those to the agent for test fits. All I had to do was describe how I wanted them to be laid out. This was a bit of an iterative process as well, but mostly because I didn't really know what I wanted at the start and it took me a while to arrive on a design that I liked. 

![table-stand-1](/assets/img/2026-10-24-3d-modelling-agent/midi-controller-enclosure-1.jpeg)

You can see the result above. Inside is an ESP32 board along with two SPDT foot switch buttons. I wrote the firmware with the help of Claude and soldered everything together once I confirmed it was all working. This was made in two parts, the enclosure box, and a bottom plate attached with some screws.

During the development process it used x-ray or cross section views into the model for test fits and making sure that everything is in the right place. You can see some examples below.

![midi-controller-enclosure-2](/assets/img/2026-10-24-3d-modelling-agent/midi-controller-enclosure-2.png)

![midi-controller-enclosure-3](/assets/img/2026-10-24-3d-modelling-agent/midi-controller-enclosure-3.png)

Overall, this technique results in a very simple workflow, assuming you can find the parts that you're working with. I was able to find both [the board](https://grabcad.com/library/ws-esp32-s3-zero-1) and [the foot switch](https://grabcad.com/library/momentary-footswitch-1) on [GrabCAD](https://grabcad.com). The foot switch model was slightly taller than my actual component but it still worked well enough. This design worked so well my dad asked me for two copies for himself, one for gigging/rehearsing and one for practicing at home.
## Conclusion

So that's my modelling agent. I have this running as a remote-control server in the `models` repo on my homelab so I can start up a session through the VPN from my phone or laptop whenever I need a model. Often times I find myself just turning straight to it for simple models when I can't find anything close enough on MakerWorld. It's been working very well. If you have an agent subscription like Claude Code or ChatGPT, or you have any kind of thinking, tool capable agent in an MCP enabled harness, you can try this for yourself. Just point your agent at the first part of this article, it should have enough context on how to set up something similar for you.

Next steps for me would be to remove the last big friction point in this workflow. Which is the fact that I still need the slicer on my laptop to actually slice and send the models off to print. I'm looking at different options for now but haven't landed on anything concrete yet. I'll post a part 2 when I do. 

Hope you find this writeup helpful and also think the workflow is very cool.