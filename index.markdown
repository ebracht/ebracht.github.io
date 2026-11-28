---
# Feel free to add content and custom Front Matter to this file.
# To modify the layout, see https://jekyllrb.com/docs/themes/#overriding-theme-defaults

layout: default #can be home for blog, currently changed to be page
title: Home

#adding an image
#first ![image description](/name of the actual file)
#with this, you can't change the image size - need to html...do like lab website?
#

#come back to this when I can figure out why the links are weird!
#<div style="width: 400px; height: 560px; overflow: hidden; position: relative;">
 # <img src="https://i.ibb.co/NdDTHJ1q/image.jpg" 
    #   onmouseout="this.src='https://i.ibb.co/NdDTHJ1q/image.jpg'" 
     #  onmouseover="this.src='https://i.ibb.co/ccLMxTsJ/image.jpg'" 
     #  alt="liz picture" 
      # style="width: 100%; height: 100%; object-fit: cover;">
#</div>

#<div align="left" style="max-width: 1200px; margin: 0 auto; text-align: left;" markdown="1"> 

#this centers whatever is inside (margin: 0 auto) and aligns it left within block
#the block can take up a max of 1200px, no margin btw top/bottom of page and block
#markdown = 1 is just necessary i think ... i was less clear on this one idk

#and then <div> after all text

---<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Liz Bracht</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet" />
  <link rel="stylesheet" href="style.css" />
  <link rel="icon" href="data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><text y='.9em' font-size='90'>🦕</text></svg>">
</head>
<body>
  <div style="max-width: 1200px; margin: 0 auto; text-align: left;">

    <!-- ===================== NAV ===================== -->
    <nav>
      <div class="nav-inner">
        <a href="index.html" class="nav-name">Liz Bracht</a>
        <button class="nav-toggle" aria-label="Toggle menu" onclick="toggleNav()">
          <span></span><span></span><span></span>
        </button>
        <ul class="nav-links" id="nav-links">
          <li><a href="/about/">About</a></li>
          <li><a href="/research/">Research</a></li>
          <li><a href="/files/BrachtCV_11.24.26.pdf">CV</a></li>
        </ul>
      </div>
    </nav>

    <!-- ===================== MAIN ===================== -->
    <main>
      <!-- main -->
      <section class="main">
        <div class="liz-photo">
          <img src="https://i.ibb.co/Zhdk7VM/liznow.jpg"
               onmouseout="this.src='https://i.ibb.co/Zhdk7VM/liznow.jpg'"
               onmouseover="this.src='https://i.ibb.co/WvLJW3gc/IMG-4996-2.jpg'"
               alt="Liz Bracht"
               style="object-fit: cover; width: auto; height: auto;" />
        </div>

        <div class="main-text">
          <h1>Liz Bracht</h1>
          <p class="title">Lab Coordinator · Boston College</p>

          <!-- BIO -->
          <h2>Welcome to my website!</h2>
          <p>
            I'm a developmental psychology researcher currently working in the 
            <a href="https://www.bccooperationlab.com" target="_blank" rel="noopener">Cooperation Lab</a>.
            I eventually hope to study the development of theories of obligation and morality, 
            and how doing so can help better consider broader existential and philosophical questions.
          </p>
          <p>
            Click to learn more about <a href="/about/">my interests</a>, 
            <a href="/research/">my current research projects</a>, and access my 
            <a href="/files/BrachtCV_11.24.26.pdf">CV</a>.
          </p>
        </div>
      </section>
    </main>

  </div>
</body>
</html>