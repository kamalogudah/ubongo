# Neural Radiance Field (NeRF)

**Source:** Mildenhall, B., Srinivasan, P. P., Tancik, M., Barron, J. T., Ramamoorthi, R., & Ng, R. (2020). *NeRF: Representing Scenes as Neural Radiance Fields for View Synthesis.* arXiv:2003.08934 [cs.CV].

A Neural Radiance Field (NeRF) is a neural network that represents a 3D scene as a continuous function. Given a 5D coordinate — 3D spatial position $(x, y, z)$ plus 2D viewing direction $(\theta, \phi)$ — the network outputs the volume density and view-dependent RGB color at that point. Novel views are then synthesized using classical volume rendering.

## Scene Representation

The scene is encoded by a fully-connected neural network $F_\Theta$:

$$F_\Theta : (x, y, z, \theta, \phi) \rightarrow (r, g, b, \sigma)$$

- **Density $\sigma$** depends only on position: it controls how much light accumulates along a ray.
- **Color $(r, g, b)$** depends on position and viewing direction: it captures view-dependent effects such as reflections and specular highlights.

## Rendering Pipeline

1. **March camera rays** through the scene to sample 3D points.
2. **Query the MLP** at each point with its position and viewing direction.
3. **Accumulate colors and densities** along each ray using differentiable volume rendering.
4. **Compare rendered pixels** to observed images and backpropagate the error.

Because the rendering function is differentiable, the NeRF can be optimized end-to-end from a set of RGB images with known camera poses.

## Key Technical Innovations

| Technique | Purpose |
|---|---|
| **Positional encoding** | Maps 5D coordinates into a higher-dimensional space so the MLP can represent high-frequency scene details |
| **Hierarchical sampling** | Allocates more samples near visible surfaces, reducing the number of network queries per ray |
| **View-dependent color** | Allows the model to represent non-Lambertian materials and reflections |
| **Continuous representation** | Avoids the memory cost of dense voxel grids; scales to high-resolution scenes |

## Impact

NeRF achieved state-of-the-art results for novel view synthesis from sparse image collections. It demonstrated that a simple MLP, combined with positional encoding and differentiable volume rendering, can represent complex real-world scenes with photorealistic detail.

## Limitations

- Requires known camera poses for training images.
- Training is slow (hours to days on a GPU).
- Rendering is slow because the MLP must be queried many times per pixel.
- Struggles with dynamic scenes, transparent objects, and large-scale scenes.

## Relationship

- NeRF is a form of **implicit neural representation** — the scene is stored in network weights rather than in an explicit mesh or voxel grid.
- It uses a fully connected network (MLP), not a [[convolutional-neural-network|CNN]], because the input is a continuous coordinate rather than a grid.
- It depends on **volume rendering**, a classical computer graphics technique.
- It is a landmark example of applying deep learning to 3D vision and graphics, alongside [[alphafold|AlphaFold]] in structural biology and [[clip|CLIP]] in vision-language learning.
- Its rendering pipeline is differentiable end-to-end, enabling optimization from only 2D images — a style of learning that influenced later generative 3D models.
