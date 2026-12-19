# ✈️ NACA 2412 Airfoil: Thin Airfoil Theory vs XFOIL 🛩️

This project compares two ways of predicting the lift and drag of the **NACA 2412**, the airfoil family used on the Cessna 172 wing:

- **Thin airfoil theory** (inviscid, incompressible potential flow)
- **XFOIL** (viscous: boundary layer, separation and stall)

Lift coefficient (CL) and drag coefficient (CD) are plotted against the angle of attack (α). The comparison is for a 2D airfoil section, not for the whole wing.

---

## 📐 Theory

For a thin airfoil in inviscid, incompressible flow:

$$C_L = 2\pi\,(\alpha - \alpha_{L0}), \qquad C_D = 0$$

- $\alpha$ is the angle of attack and $\alpha_{L0}$ the zero-lift angle, both in radians.
- $\alpha_{L0}$ is zero only for a symmetric airfoil. The NACA 2412 is cambered, and its camber line gives a zero-lift angle of about −2.08°.
- Drag is zero because the flow has no viscosity (d'Alembert's paradox).
- Stall cannot appear, because the theory has no boundary layer that could separate.

## 🧪 XFOIL

XFOIL couples a panel method with an integral boundary-layer model. It captures skin friction, pressure drag and the onset of stall, but it **does not solve the full Navier-Stokes equations**. That would need a CFD solver such as OpenFOAM or ANSYS Fluent.

---

## 📊 Results

| α | CL theory | CL XFOIL | Theory vs XFOIL |
|---|---|---|---|
| 0° | 0.23 | 0.28 | −18% |
| 5° | 0.78 | 0.81 | −4% |
| 8° | 1.11 | 1.04 | +7% |
| 10° | 1.32 | 1.16 | +14% |
| 12° | 1.54 | 1.28 | +21% |
| 14° | 1.76 | 1.12 | +57% |

- **Lift:** the two agree within about 10% between 4° and 8°. Above that the boundary layer thickens and XFOIL falls below the straight line, reaching its maximum CL of 1.28 at 12° before stall.
- **Drag:** theory gives zero at every angle. XFOIL gives about 0.016 at low angles and 0.085 at 14°.

Open the notebook in Colab and choose **Run all** to draw the lift and drag plots.

---

## ⚠️ Data note

The original XFOIL polar file is not in this repository. The values in the notebook were read from the plot saved in its first version (about ±0.005 in CL and ±0.0003 in CD). The Reynolds number of that run was not recorded here.

## 🔧 Corrections to the first version

- XFOIL results were labeled "Navier-Stokes". They are now labeled XFOIL.
- The lift formula ignored camber (CL = 2πα). It now includes the zero-lift angle.
- The inviscid drag was set to 0.005. It is now zero.

---

## 📚 References

- Anderson, J. D. *Fundamentals of Aerodynamics*, McGraw-Hill
- Abbott & Von Doenhoff, *Theory of Wing Sections*, Dover Publications
- Drela, M. *XFOIL: An Analysis and Design System for Low Reynolds Number Airfoils*, 1989

---

## 📬 Author

**Helin Hilda Uluğtürken**  
Started at Saint Michel High School · now Mechanical Engineering, Politecnico di Torino
