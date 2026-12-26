<script>
  import heroImg from "./assets/rest_of_the_loop.gif";
  import Projectpage from "./lib/projectPage.svelte";
  import ContactInfo from "./lib/ContactInfo.svelte";

//kiki engine images

import kikiPoster from "./assets/Group_project_poster.png"
import runnerMenu from "./assets/kiki_runner_title_screen.png"
import kiWire from "./assets/wireframeRunner.png"

// masters diss images

import taaEval from "./assets/taa_eval_ex.png"
import ghosting from "./assets/ghosting-Noghosting.drawio.png"
import compactTaa from "./assets/taa_compact.drawio.png"
import motionVectors from "./assets/motion_vector_comp.png"

import fencingDemo from "./assets/bcs_diss_gif.gif"
import moveAiMocap from "./assets/move.ai_mocap.png"

//house always spins

import catGuy from "./assets/catGuy.png"
import Casino from "./assets/casino3.png"
import multi from "./assets/kb24JO.png"
import main from "./assets/wPvkB_.png"

import chronotrace from "./assets/medium.png"
import orion from "./assets/orion.jpg"

</script>

<div id="container" class=" mx-auto my-6 w-11/12 max-w-4xl sm:my-10 sm:w-5/6 lg:my-12 lg:w-3/4 ">
  <div id="col" class="flex flex-col items-start gap-y-8 lg:flex-row lg:gap-x-[5%]">
    <div id="intro-column" class=" w-full lg:sticky lg:top-12 lg:w-1/3 lg:shrink-0">
      <div id="intro-container" class="flex flex-col">
      
        <div id="name" class=" text-2xl text-center font-bold leading-tight"> Saud AbuKhodair</div>
        <img src={heroImg} alt="hero" class=" size-11/12 mx-0" />

        <ContactInfo />

        <div class=" pt-2 text-justify ml-5 ">
          I'm a University of Leeds graduate with a degree in High Performance Graphics
          and Games Engineering. I'm passionate about game development and 3D graphics,
          and I'm pursuing a career in games, VFX, or the wider computer graphics industry.
          My current interests center on procedural animation and post-processing shaders.
        </div>

      </div>
    </div>
    <div id="content-column" class="min-w-0 w-full  lg:flex-1">
      <!-- Edit each project's text and image list here. -->
      <Projectpage
        images={[kikiPoster, runnerMenu, kiWire]}
        title="KIKI ENGINE"
        body="Built a C++ game engine from scratch as part of a five-person team, with Vulkan rendering, physics, animation, audio, and UI systems. My work included a GLB/glTF asset pipeline and a Blender tagging addon that lets level designers define colliders, triggers, hazards, and spawn points directly in their 3D scenes."
        technologies="Vulkan, C++, Blender, Jolt, Assimp, EnTT, glTF/GLB"
        linkLabel="View repo"
        link="https://github.com/Kiki-Engine/kiki"
      />
      
      <Projectpage
        images={[compactTaa, ghosting, taaEval, motionVectors]}
        title="Masters Dissertation"
        body="Investigated ways to reduce ghosting in temporal anti-aliasing (TAA) by comparing different history validation methods. I extended KIKI Engine with motion vectors, subpixel camera jitter, and history buffers, creating a TAA pipeline to evaluate how these methods handle data from previous frames."
        technologies="Vulkan, C++, Blender, Jolt, Assimp, EnTT, glTF/GLB"
      />
      <Projectpage 
        images={[moveAiMocap, fencingDemo]}
        title="Bachelors Dissertation"
        body="How much of a fencer’s movement can you reconstruct from just their head and hands? I built a full-body inverse kinematics system in Unity for VR fencing avatars. It uses those three tracking points to estimate how the avatar’s arms, legs, hips and spine move as the player fences."
        technologies="Unity, C#"
        linkLabel="View presentation"
        link="https://docs.google.com/presentation/d/1ELk-7-RCCofUL002pHSZ7Ffxs-p3cKj6pru8pG1LseI/edit?usp=sharing"
      />
      <Projectpage
        images={[main, multi, catGuy, Casino]}
        title="The House Always Spins"
        body="Created a game in Godot for Juniper Devs' Super Serious Game Jam with around eight teammates contributing at different stages. I helped bring the team together and maintain a consistent creative vision, contributed 3D models, and wrote roughly a third of the code, including most of the game's AI."
        technologies="Godot, Blender"
        linkLabel="View itch.io page"
        link="https://kure-kame.itch.io/the-house-always-spins"
      />
      <Projectpage
        title="Chronotrace"
        images={[chronotrace]}
        award="1st overall at GreatUniHack 2024"
        body="Where does your computer send data while you're away from the keyboard? We built a desktop tool that records incoming and outgoing traffic in the background. Our interactive globe lets you look back through those connections and spot unexpected destinations."
        technologies="Svelte, JavaScript, Python, FastAPI"
        linkLabel="View devpost"
        link="https://devpost.com/software/chronotrace"
      />
      <Projectpage
        title="ORION"
        images={[orion]}
        award="Winner of Marshall Wace’s Bridging Worlds challenge at DurHack X"
        body="We built a fortune teller who might predict the next hill on your hike using IBM’s stock price. ORION finds a historical chart shaped like your data and uses what happened next as your forecast. We modelled and rigged him in Blender for a PS1-era look."
        technologies="Svelte, Plotly.js, FastAPI, NumPy, scikit-learn, Blender"
        linkLabel="View devpost"
        link="https://devpost.com/software/orion-efom8k"
      />
    </div>
  </div>
</div>
