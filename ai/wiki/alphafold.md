# AlphaFold

**Source:** Senior, A. W., Evans, R., Jumper, J., Kirkpatrick, J., Sifre, L., Green, T., Qin, C., Žídek, A., Nelson, A. W. R., Bridgland, A., Penedones, H., Petersen, S., Simonyan, K., Crossan, S., Kohli, P., Jones, D. T., Silver, D., Kavukcuoglu, K., & Hassabis, D. (2020). *Improved protein structure prediction using potentials from deep learning.* Nature 577, 706–710.

AlphaFold is a deep-learning system for predicting the 3D structure of a protein from its amino acid sequence. It was developed by DeepMind and achieved a major breakthrough in the CASP13 protein structure prediction assessment in 2018.

## The Protein Folding Problem

A protein's function is largely determined by its 3D structure, but experimentally determining structures (via X-ray crystallography or cryo-EM) is difficult and time-consuming. The computational challenge is to predict the structure from the one-dimensional amino acid sequence alone.

## How AlphaFold Works

AlphaFold uses a two-stage approach:

1. **Distance prediction:** A deep neural network (similar to an image-recognition [[convolutional-neural-network|CNN]]) predicts a probability distribution over the distance between every pair of residues in the protein. It also predicts backbone torsion angles.
   - Inputs: amino acid sequence + multiple sequence alignment (MSA) features
   - Output: a **distogram** — a discrete probability distribution over distances for each residue pair

2. **Structure optimization:** The predicted distances are combined into a protein-specific potential (a "potential of mean force"). A simple gradient descent algorithm then optimizes the protein's torsion angles to minimize this potential, producing the final 3D structure.

## Why It Worked

- Distance predictions provide more information than binary contact predictions.
- Predicting a distribution (not just a point estimate) captures uncertainty and helps guide optimization.
- Using gradient descent rather than expensive sampling methods like simulated annealing makes structure generation efficient.
- The whole chain can be optimized simultaneously, rather than breaking long proteins into independent domains.

## CASP13 Results

AlphaFold outperformed all other methods in the free-modeling (FM) category:

- Predicted high-accuracy structures (TM-score ≥ 0.7) for 24 out of 43 free-modeling domains.
- The next best method achieved high accuracy for only 14 out of 43 domains.
- It also performed well on template-based modeling, even without using templates.

## Impact

AlphaFold demonstrated that deep learning can make accurate predictions in a domain where direct labels are sparse and the problem has strong physical constraints. It was a landmark application of [[transfer-learning|transfer learning]] and [[convolutional-neural-network|CNNs]] outside traditional computer vision.

## Relationship

- AlphaFold is a [[foundation-models|foundation-model]]-style system: it is trained on the Protein Data Bank (PDB) and then applied to predict new protein structures.
- Its success helped establish deep learning as a credible tool in computational biology and structural biology.
- It shares a philosophy with [[neural-radiance-field|NeRF]]: use a neural network as an implicit representation and optimize it with a differentiable, physically grounded objective.
- Like [[clip|CLIP]] and [[GPT-3]], it shows how large-scale training and careful task formulation can produce zero-shot or few-shot capabilities in a specialized domain.
- The distogram representation is an example of predicting structured uncertainty, a technique related to [[uncertainty-quantification|uncertainty quantification]] in machine learning.
