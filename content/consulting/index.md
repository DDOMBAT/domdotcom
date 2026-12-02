+++
draft = false
title = "Consulting"
aliases = ["/tutoring/"]
+++

<p class="intro">
      I help artists, museums, creative studios, 
      and production companies realise their creative visions by
      developing and delivering technically complex installations,
      prototypes, and interactive experiences.
</p>

<div class="consulting-gallery">
  <img src="car-welding-repair.png" alt="Truck Welding Repair">
  <img src="button-wiring.jpg" alt="Terumo BST Button Wiring">
  <img src="3d-modeling.jpg" alt="3D Modeling">
  <img src="hanging-gardens-install.JPG" alt="Hanging Gardens Install">
  <img src="effecto-mariposa-prototype.jpg" alt="3D Modeling">
  <img src="LED-BOARD-1-SCREEN-SHOT.png" alt="CUSTOM LED BOARD">
</div>

<div class="consulting-specialties">
  <h2>Focus:</h2>	
  <p>Exhibit Design<p/>
  <p>Electronics &amp; Prototyping</p>
  <p>Lighting Design</p>
  <p>Software Engineering</p>
  <p>Metal Fabrication</p>
  <p>Mechanical Systems</p>
  <p>Laser Cutting</p>
  <p>3D Modeling</p>
</div>



<style>



.intro {
  font-size: clamp(20px, 2.6vw, 29px);
  line-height: 1.45;
  letter-spacing: -0.025em;
  max-width: 850px;
  margin: 0 0 90px;
  font-weight: 400;
}

/* Three-photo gallery */

.consulting-gallery {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 16px;
  margin-top: 60px;
}


/* This was causing issues cropping image
.consulting-gallery img {
  width: 100%;
  aspect-ratio: 4 / 3;
  object-fit: cover;
  display: block;
}*/


.consulting-gallery img {
  width: 100%;
  height: 100%;
  aspect-ratio: 3 / 4;
  object-fit: cover;
  display: block;
}


/* Specializations */


/* Specializations */

.consulting-specialties {
  width: 100%;
  max-width: 850px;
  margin: 60px auto 0;
  text-align: center;
}

.consulting-specialties h2 {
  font-size: clamp(24px, 2.6vw, 32px);
  font-weight: 500;
  margin: 0 0 25px;
}



.consulting-specialties p {
  display: block;
  width: 100%;
  list-style: none !important;
  font-size: clamp(20px, 2.6vw, 29px);
  font-weight: 400;
  letter-spacing: -0.025em;
  line-height: 1.45;
  text-align: center;
  padding: 0 !important;
  margin: 0 !important;
}

.consulting-specialties p::before,
.consulting-specialties p::marker {
  content: none !important;
}


/* Mobile */

@media (max-width: 700px) {
  .intro {
    margin-bottom: 60px;
  }

  .consulting-gallery {
    grid-template-columns: 1fr;
    gap: 20px;
    margin-top: 40px;
  }

  .consulting-specialties {
    margin-top: 50px;
  }

  .consulting-specialties h2 {
    margin-bottom: 20px;
  }
}

</style>