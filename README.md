# Hertzian Contact in Rail–Wheel Mechanics

A finite element (FE) study of the contact stresses between a train wheel and a rail, done in **Ansys Workbench 2026 R1 (Student)** using CAD from **SOLIDWORKS**.

The model has a wheel resting on a **UIC 60 rail**. The rail is fixed to **prestressed concrete sleepers**. The goal is to see how stress builds up where the wheel touches the rail, and to compare it with **Hertzian contact theory**.

![Results animation](New%20folder/results_railway.gif)

---

## Model

| Part | Material | Young's modulus | Poisson's ratio |
|---|---|---|---|
| Rail (UIC 60) | High-carbon steel | 210 GPa | 0.30 |
| Wheel | Cast medium-to-high carbon steel | 205 GPa | 0.30 |
| Sleepers | Prestressed concrete | 40 GPa | 0.20 |

**Setup**
- **Analysis:** static structural, large deformation
- **Wheel–rail contact:** frictional (μ = 0.3)
- **Rail–sleeper contact:** bonded
- **Supports:** a fixed support, plus elastic supports under the sleepers to act as the ballast
- **Load:** a vertical wheel load, plus a small rotation applied to the wheel
- **Mesh:** about 28,000 nodes and 103,000 elements
- **Solve:** converged with 0 errors in about 12 minutes

---

## Results

| Result | Max value |
|---|---|
| Total deformation | 18.19 mm |
| Von Mises stress | 2023 MPa |
| Maximum principal stress | 3025 MPa |
| Equivalent elastic strain | 0.0155 |
| Contact pressure | 13.89 MPa |
| Frictional stress | 0.22 MPa |

### Total deformation
![Total deformation](New%20folder/Screenshot%202026-12-14%20083238.png)

### Von Mises stress
![Von Mises stress](New%20folder/Screenshot%202026-12-14%20083224.png)

### Maximum principal stress
![Maximum principal stress](New%20folder/Screenshot%202026-12-14%20083216.png)

### Equivalent elastic strain
![Equivalent elastic strain](New%20folder/Screenshot%202026-12-14%20083231.png)

### Maximum principal elastic strain
![Maximum principal elastic strain](New%20folder/Screenshot%202026-12-14%20083208.png)

### Strain energy
![Strain energy](New%20folder/Screenshot%202026-12-14%20083201.png)

### Contact pressure
![Contact pressure](New%20folder/Screenshot%202026-12-14%20083134.png)

### Frictional stress
![Frictional stress](New%20folder/Screenshot%202026-12-14%20083056.png)

### Contact status
![Contact status](New%20folder/Screenshot%202026-12-14%20083141.png)

The stress is concentrated where the wheel touches the rail head, and it spreads down into the rail. The rest of the wheel, the rail and the sleepers carry very little stress.

---

## Known issues and their reasons

**1. The contact pressure is too low: 13.9 MPa, where Hertz theory expects around 1000 MPa.**
*Reason:* the mesh at the contact is too coarse. The contact elements are about 30 mm long, but the real contact patch between a wheel and a rail is only 5–8 mm wide. The load gets spread over a much bigger area than in reality, so the pressure comes out far too low.

**2. The peak stresses (2023 MPa von Mises, 3025 MPa principal) are higher than the yield strength of steel.**
*Reason:* the material is linear elastic, so it never yields, and the coarse mesh creates a sharp stress spike (a singularity) at the edge of the contact. These peaks show where the stress is highest, not its real value.

**3. The total deformation of 18 mm looks very large.**
*Reason:* most of it is the wheel moving as a whole because of the rotation applied to it. The rail itself hardly deflects.

**4. The solver gave 10 warnings (no errors).**
*Reason:* some contact regions overlap, a few nodes are over-constrained (shown in pink on the contact status plot), and some elements are tetrahedra and wedges instead of bricks.

**5. An earlier run had the wrong concrete stiffness. This is now fixed.**
*Reason:* the concrete's Young's modulus was entered as 40 Pa instead of 40 GPa. It was corrected and the model was solved again. All results above are from the corrected run.

---

## Future work

- Refine the mesh at the contact (element size of 1 mm or less) so the result can be compared with Hertz theory
- Calculate the Hertz contact pressure and patch size by hand and compare them with the FE results
- Use an elastic–plastic rail material
- Try different wheel loads and friction values

---

## Files

| File | What it is |
|---|---|
| `ana.wbpj` + `ana_files/` | Ansys Workbench project |
| `rail ass.STEP` | Assembly imported into Ansys |
| `*.SLDPRT`, `*.SLDASM` | SOLIDWORKS parts and assemblies |
| `New folder/results.pdf` | Full solver output |
| `New folder/results_railway.gif` | Results animation |
| `New folder/*.png` | Result screenshots |

The Ansys result file (`file.rst`, about 650 MB) is not included because it is too large for GitHub. Open `ana.wbpj` in Ansys and click **Solve** to create it again.

---

**Author:** Kartik, Mechanical Engineering, Gati Shakti Vishwavidyalaya
