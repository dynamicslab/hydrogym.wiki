# 21st of March 2024

* (@ludgerpaehler) Large refactor of the existing CI infrastructure in which `black` has been replaced by `yapf`, and `codespell` has been introduced to check the correct spelling throughout the repository.
* (@ludgerpaehler) All tests have been patched, and should be fully working now.
* (@ludgerpaehler) The documentation has been further expanded with Sphinx's `autosummary` which auto-summarizes the entirety of the API, which can be searched on the [webpage](https://hydrogym.readthedocs.io/en/latest/_autosummary/hydrogym.html)
* (@ludgerpaehler) Front page of the webpage has been cleaned up with panels to highlight some of our key features.
* (@ludgerpaehler) Meshes have been refactored to live in their own [HuggingFace Dataset](https://huggingface.co/datasets/dynamicslab/hydrogym-meshes)
* (@ludgerpaehler) Checkpoints have been refactored to live in their own [HuggingFace Dataset](https://huggingface.co/datasets/dynamicslab/hydrogym-checkpoints)
* (@jcallaham) Add iterative eigensolvers (shift-invert Arnoldi + Krylov-Schur) in [#176](https://github.com/dynamicslab/hydrogym/pull/176)
* (@jcallaham) Testing lower-resolution mesh for backwards facing step ([#177](https://github.com/dynamicslab/hydrogym/pull/177))

# 28th of March 2024