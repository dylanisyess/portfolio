# Dylan Lin — Engineering Portfolio

High school junior at Arcadia High School (Class of 2028) · Arcadia, CA
Interests: guidance, navigation & control (GNC) and robotics for space

[Parakeat repo](https://github.com/dylanisyess/Parakeat) · [Astraknot](https://astraknot.netlify.app) · [After the Storm](https://after-the-storm.streamlit.app/) · [LinkedIn](https://www.linkedin.com/in/dylan-lin-dev) · [stinkydofu.dev](https://stinkydofu.dev)

---

## Parakeat — open-source thrust-vector-controlled rocket
*Personal project · Jul 2026–present*

<p>
  <img src="images/parakeat-test-stand.jpg" width="49%" alt="Parakeat gimbal test stand">
  <img src="images/parakeat-gimbal.jpg" width="49%" alt="Two-axis gimbal driven by two servos">
</p>

A controller that keeps a finless model rocket upright by steering its motor.
- Derived controller gains from a physical model of the rocket using pole placement, then tested them in simulation before building hardware.
- Mapped 3,721 starting conditions in simulation: 93% of starts within 45° recovered (2,617 of 2,806).
- Conditional anti-windup cut worst-case overshoot from 18.9° to 2.1°.
- Derived a servo-lag stability limit (ωn < 2ζ/τ ≈ 132 rad/s) with the Routh-Hurwitz criterion and verified it in Mathematica.
- **Current build (Dec 2026):** two-axis gimbal test stand driven by two servos (pictured).

AI models wrote much of the simulation code; the control math and design decisions are mine, documented in public learning notes in the [repo](https://github.com/dylanisyess/Parakeat).

---

## Astropollen — electroadhesion pollination for space habitats
*Conrad Challenge, aerospace category · Jul 2026–present*

<p>
  <img src="images/astropollen-transfer-1.jpg" width="40%" alt="Pollen on the charged electrode">
  <img src="images/astropollen-transfer-2.jpg" width="40%" alt="Pollen transferring between electrodes">
</p>

Moves pollen between surfaces with electrostatic forces, inspired by how laser printers move toner, so plants in space-habitat growth chambers can be pollinated without wind, insects, or direct contact.
- Built hardware that controls the electric field with two ion generators and discharge lines; testing 20 field strengths.
- Added bleed resistors to drain leftover charge after pollen kept bouncing between surfaces.
- Pictured: a transfer test between two electrodes.

---

## FTC Team 26607 (Eclipsed) — custom swerve drive
*Co-founder · Aug 2024–present*

<p>
  <img src="images/ftc-swerve-chassis.jpg" width="32%" alt="Early swerve chassis">
  <img src="images/ftc-swerve-modules-1.jpg" width="32%" alt="Swerve modules during testing">
  <img src="images/ftc-robot.jpg" width="32%" alt="Competition robot with swerve drive">
</p>

Co-founded a rookie FIRST Tech Challenge team and built a custom swerve drivetrain, writing the inverse kinematics and module control.
- Design Award, 1st Place (2025) · THINK Award, 2nd Place (2026)

---

## FRC Team 867 (Absolute Value) — electrical, software & control systems
*Electrical, software & control systems lead · Aug 2025–present*

<p>
  <img src="images/frc867-robot.jpg" width="40%" alt="FRC 867 robot">
  <img src="images/frc867-night-test.jpg" width="53%" alt="Testing the robot at night">
</p>
<p>
  <img src="images/frc867-cad-1.jpg" width="49%" alt="2026 robot CAD">
  <img src="images/frc867-cad-2.jpg" width="49%" alt="2026 robot CAD, shooter side">
</p>

- Wired the robot's electrical system; built Limelight vision alignment and wrote shooter and intake code.
- Assisted with CAD for the 2026 robot (renders above).
- Raised $15,000 for the team by visiting 200+ local businesses.
- NASA JPL Invention Challenge, 1st Place (Dec 2025), with Arcadia High's Engineering Design & Development program.

---

## Software & data projects

- **[Astraknot](https://astraknot.netlify.app)** — NASA Space Apps Challenge, 3rd Place, Los Angeles (2026). A 3D app comparing lunar landing sites by sunlight and Earth visibility, using JPL Horizons ephemerides and lunar terrain models.
- **[After the Storm](https://after-the-storm.streamlit.app/)** — Congressional App Challenge, 3rd Place (2026). A gradient-boosted model trained on 125,000+ beach water samples that forecasts bacteria risk at 134 Los Angeles and Ventura County beaches (AUC 0.87).

---

## Electric guitar build
*Engineering class project*

<p>
  <img src="images/guitar-body.jpg" width="40%" alt="Finished guitar body">
  <img src="images/guitar-assembly.jpg" width="40%" alt="Guitar during assembly and wiring">
</p>

Finished and wired the guitar body myself.

---

## Experience & outreach
- **Digantara** — Student intern (Nov 2026–present): orbit estimation with noisy, gappy sensor data
- **TypeTwo** — Design intern (Jun–Aug 2026): 7-DOF robotic hand for space construction robots; compared tactile sensors
- **Wastely** — Technical intern (Oct 2026–present): computer vision for waste sorting
- **FIRST Southern California Student Advisory Council** — 1 of 15 students (2026–27); taught coding and design to 500+ students
- **Robotics mentoring** — mentor FLL and FTC teams across the San Gabriel Valley
