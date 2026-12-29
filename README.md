# inference.zerr-remote.de

Static website for ISHDU inference: batch and live inference in the EU,
open models in native BF16 precision, exactly as delivered by the authors.
No quantization, zero data retention.

Plain static HTML and CSS. Light and dark follow the visitor's system setting.
Served with GitHub Pages from the `main` branch (root). The custom domain is
in the `CNAME` file; DNS is pointed at GitHub Pages separately.

The finetune lists on the model pages are generated from the verified count of
28 December 2026 (`finetunes-voll.csv`, declared `base_model` relations only)
by `build_model_pages.py` in the project workspace.
