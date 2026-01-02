# Physics-Informed-Neural-Networks-for-Temperature-Field-Prediction-in-PBF-LB-M

During metal additive manufacturing, thermal factors signiffcantly inffuence the shape and
quality of the manufactured components. Accurate predictions of the temperature ffeld variations
 during manufacturing are critical. This can help reduce deformation in the ffnal product
caused by heat accumulation and overheating, and thus reduce costs and improve product
yield rates. The conventional approach for the temperature prediction involves using the ffnite
 element method (FEM) to calculate the temperature ffeld. However, this method usually
requires considerable computational times and has high memory demands. In this work, the
feasibility of applying physics-informed neural networks (PINNs) to solve transient heat conduction
 problems in two-dimensional space without labeled data is demonstrated. After the
thermal model for powder bed fusion of metal with laser beam (PBF-LB/M) was established,
PINNs were applied to rectangular and irregular two-dimensional shapes to predict the temperature
 ffeld of different timestamps respectively. The prediction accuracy varies slightly
varies under different conffgurations. For rectangular geometries, the accuracy can exceed
about 89%, while for irregular geometries, it remains above 85%. For the melting pool area
in the single-track model, the accuracy can reach as high as 98%. Additionally, transfer learning
 was utilized to reduce the prediction time of a pre-trained model when applied to new
conffgurations. The time required to train a PINN model can be reduced by approximately
90% when focusing on different material properties and manufacturing parameters, and by
about 80% when considering geometries with similarities. Finally, by integrating PINNs with
a variational autoencoder (VAE), the relative deviation between the predicted temperature
ffelds and the simulated temperature ffelds is reduced by 30% – 40%, improving the overall
accuracy of the ffnal predicted results by 2% – 5% within the same number of iterations. The
ffndings of this work proves the feasibility of PINN in accurate predicting temperature ffelds
during PBF-LB/M. The predicted temperature ffelds further enable a better process parameter
optimization in the real manufacturing process.

## 🔥 Background — Metal Additive Manufacturing
![Metal Additive Manufacturing](Metal_addtive_manufacturing.png)

---

## 🧠 Heat Source Modeling
![Heat Source Model](heat_source_model.png)

---

## 📐 Example Geometries
### Rectangular Geometry
![Rectangles](Example_rectangles.png)

### Irregular Geometry
![Irregular Geometry](Example_irregular_geometry.png)

---

## 🔬 PINN Model Structure
![PINN Structure](PINN_structure.png)

---

## 🔄 PINN Workflow
![PINN Workflow](PINN_workflow.png)

---

## 🧩 VAE + PINN Hybrid Model
![PINN + VAE](PINN+VAE.png)

---

## 🧠 VAE Network Structure
![VAE Structure](VAE_structure.png)

---

## ⚡ Transfer Learning Framework
![Transfer Learning](Transfer_learning.png)

---

## 📄 Thesis Document
(available in the repository)
