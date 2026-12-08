layout: page
title: farsickness
permalink: /farsickness
<!DOCTYPE html>
<html>
<head>
  <title>farsickness</title>
  <style>
    /* The main container that holds everything */
    #stage {
      position: relative;
      width: 100vw;
      height: 100vh;
    }

    /* The whole page is a dark blue gradient */
    body {
      background: radial-gradient(circle at 50% 40%, #213885 0%, #081849 70%, #050d2e 100%);
    }

    /* Each line of the poem */
    .line {
      position: absolute;
      left: 50%;
      transform: translateX(-50%);  /* shifts back by half its own width to truly center */
      font-size: 1.2rem;
      opacity: 0;  /* hidden by default */
      transition: opacity 2.5s ease-in-out;  /* fade in smoothly */
      color: #ECDFD2;
    }
    .line.show { opacity: 1; }

    /* The container at the bottom that holds the path and the moving dot */
    #progress-container {
      position: absolute;
      bottom: 10vh;  /* 10% up from the bottom */
      left: 8vw;
      right: 4vw;
      height: 2px;
    }

    /* The faint line the dot travels along */
    #path {
      position: absolute;
      top: 50%;
      width: 100%;
      height: 1px;
      background: #CCCACC44;
    }

    /* The glowing dot that moves along the path */
    #traveler {
      position: absolute;
      top: 50%;
      left: 0;  /* starts at the far left */
      width: 12px;
      height: 12px;
      margin-top: -6px;   /* half of height, to center vertically */
      margin-left: -6px;  /* half of width, to center horizontally */
      border-radius: 50%;  /* makes it a circle */
      background: #ECDFD2;
      box-shadow: 0 0 15px 4px #213885, 0 0 30px 8px #5F3475;  /* glow effect */
      transition: left 1.5s ease-in-out;  /* smoothly slides */
    }

    /* The label under the right end of the path */
    #home {
      position: absolute;
      bottom: 10vh;
      right: 4vw;
      transform: translateY(150%);  /* pushes it below the line */
      font-size: 0.8rem;
      color: #CCCACC;
      text-transform: uppercase;
    }

    /* Shooting star is a container with a glowing head and a gradient tail */
    .star {
      position: absolute;
      transform-origin: 0 0;  /* rotation happens around the star's origin point */
    }

    /* The bright circular head of the star */
    .star .head {
      position: absolute;
      left: -4px;
      top: -4px;
      width: 8px;
      height: 8px;
      border-radius: 50%;
      background: #fff;
      box-shadow: 0 0 10px 4px #ECDFD2, 0 0 25px 10px #5F3475, 0 0 40px 15px #893172;
    }

    /* The fading tail behind the star */
    .star .tail {
      position: absolute;
      right: 0;
      top: -1px;
      width: 220px;
      height: 3px;
      transform-origin: right center;
      background: linear-gradient(
        to left,
        #fff 0%,
        #ECDFD2 10%,
        #893172 40%,
        #5F3475 70%,
        transparent 100%
      );
      filter: drop-shadow(0 0 6px #ECDFD2) drop-shadow(0 0 15px #893172);
    }

    /* Tiny floating dots that slowly drift upward */
    .dust {
      position: absolute;
      border-radius: 50%;
      background: #ECDFD2;
      z-index: 1;
      animation: floatDust linear infinite;  /* starts the animation */
    }

    /* AI helped me with this - KeyFrame animation: move up and slightly right, fade in then out */
    @keyframes floatDust {
      0%   { transform: translateY(0) translateX(0); opacity: 0; }
      10%  { opacity: var(--max-opacity, 0.3); }
      90%  { opacity: var(--max-opacity, 0.3); }
      100% { transform: translateY(-100px) translateX(20px); opacity: 0; }
    }
  </style>
</head>
<body>
  <div id="stage">
    <!-- The progress bar area -->
    <div id="progress-container">
      <div id="path"></div>
      <div id="traveler"></div>
    </div>
    <!-- The small label on the right -->
    <div id="home">a place I've never been - By: "C" - Anon <a href="https://www.tiktok.com/@lovelettersandstories/video/7218670398165077291" target="_blank">Source</a></div>
  </div>

  <script>
    // The Poem
    const poem = [
      "I feel homesick for a place I've never been",
      "I feel a longing to get up and leave",
      "Not only leave this place",
      "That I know all too well",
      "But leave everyone that inhabits it as well",
      "Some nights I daydream",
      "Of what it would be like to just disappear",
      "Not telling a single soul",
      "Of what I'm planning to do",
      "I'd pack my things",
      "And I would leave not only this town",
      "But who I was behind as well",
      "I'd figure it out along the way",
      "Not having a single plan for what's ahead",
      "But I just can't help but think",
      "That I feel homesick",
      "Homesick for a place",
      "I've never been Before."
    ];

    const stage = document.getElementById("stage");
    const traveler = document.getElementById("traveler");

    // loop through each poem line, create a <div> for it, set its
    // vertical position, and add it to the stage.
    const lines = poem.map((text, i) => {
      const el = document.createElement("div");
      el.className = "line";
      el.textContent = text;
      el.style.top = (6 + i * 4.2) + "%";  // stack them evenly down the screen
      stage.appendChild(el);
      return el;
    });

    let revealed = 0;  // how many lines have been shown so far

    // Create 40 tiny dots at random positions with random sizes and speeds.
    for (let i = 0; i < 40; i++) {
      const d = document.createElement("div");
      d.className = "dust";
      const size = Math.random() * 2 + 1;  // size between 1 and 3 px
      d.style.width = size + "px";
      d.style.height = size + "px";
      d.style.left = Math.random() * 100 + "vw";
      d.style.top = Math.random() * 100 + "vh";
      d.style.setProperty("--max-opacity", Math.random() * 0.4 + 0.1);  // brightness
      d.style.animationDuration = (Math.random() * 15 + 10) + "s";  // 10-25s
      d.style.animationDelay = "-" + (Math.random() * 15) + "s";  // start mid-animation
      stage.appendChild(d);
    }

    // Creates a star at (x, y) that flies outward in a random direction.
    // AI helped with this function for specifically: displacement math, rotation math, and the animation keyframes.
    function spawnStar(x, y) {
      const s = document.createElement("div");
      s.className = "star";
      s.innerHTML = '<div class="tail"></div><div class="head"></div>';

      s.style.left = x + "px";
      s.style.top  = y + "px";

      const angle = Math.random() * Math.PI * 2;  // random direction (0-360°)
      const dist  = 180 + Math.random() * 150;    // random travel distance
      const dx = Math.cos(angle) * dist;          // horizontal displacement
      const dy = Math.sin(angle) * dist;          // vertical displacement
      const rot = angle;                          // rotate the tail to match direction

      stage.appendChild(s);

      // Animate the star along its path using the Web Animations API.
      s.animate(
        [
          // Start: at origin, invisible
          { transform: `translate(0,0) rotate(${rot}rad)`, opacity: 0, offset: 0 },
          // 15% of the way: quick fade-in
          { transform: `translate(${dx * 0.15}px, ${dy * 0.15}px) rotate(${rot}rad)`, opacity: 1, offset: 0.15 },
          // End: at final position, faded out
          { transform: `translate(${dx}px, ${dy}px) rotate(${rot}rad)`, opacity: 0, offset: 1 }
        ],
        { duration: 1200, easing: "cubic-bezier(0.25, 0.46, 0.45, 0.94)", fill: "forwards" }
      );

      // Remove the star element from the DOM after the animation finishes.
      setTimeout(() => s.remove(), 1300);
    }

    // Every click: spawn a star, reveal the next poem line, and move the dot.
    document.addEventListener("click", (e) => {
      spawnStar(e.clientX, e.clientY);

      // Reveal the next poem line (if any are left).
      if (revealed < lines.length) {
        lines[revealed].classList.add("show");
        revealed++;
      }

      // Move the dot along the path proportionally to how many lines are shown.
      const progress = (revealed / lines.length) * 100; 
      traveler.style.left = progress + "%";
    });
  </script>
</body>
</html>
