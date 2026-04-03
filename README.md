# AI & Mathematics Visualizations

A collection of interactive Jupyter notebooks exploring concepts across mathematics, machine learning, and AI — with a focus on visual intuition.

## Categories

| Category | Description |
|---|---|
| [foundations/](foundations/) | Linear algebra, calculus, probability, statistics |
| [optimization/](optimization/) | Gradient descent, convex optimization, constrained optimization |
| [classical-ml/](classical-ml/) | Regression, SVMs, decision trees, clustering, dimensionality reduction |
| [deep-learning/](deep-learning/) | Neural networks, CNNs, RNNs, transformers, attention |
| [generative-ai/](generative-ai/) | VAEs, GANs, diffusion models, flow matching |
| [math-explorations/](math-explorations/) | Standalone math topics — fractals, chaos theory, number theory |

## Structure

Each sub-project lives inside a category directory and contains:
- `README.md` — what it covers and how to run it
- `requirements.txt` — Python dependencies
- Numbered notebooks (`01-`, `02-`, ...) indicating reading order

## Getting Started

```bash
cd <category>/<sub-project>
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook
```
