# Main Objectives:

- Generate a surrogate model for Linear GENE Flux tube simulations
  - Regress the instability Growth rate, frequency and diffusivities
    - Use these to identify the instability modes with the fingerprints method 
  - Classify:
    - define a stability criteria; how long do we run for with nothing before we classify the run as stable? 
    - the stable vs non-stable parameter region
    - the MHD-like (macro instability) region
    - Use Lorenzo's Classification active learning to refine the boundaries and generate more regression data that is not stable or MHD-like unstable
  - Resolution
    - Consistency Checks
      - Perform consistency checks on a small set and use the most needed resolution for the rest of the samples
      - Explore the possibility of gradually increasing resolution and using checkpoints to reduce compute needed for consistency checks
      - Maybe we could make an amortised inference model that tries to guess the required resolution and gets better at guessing with every consistency check.
    - Numerical Instabilities
      - Check by eye a small subset of samples for numerical instabilities with the ballooning angle plots
      - Make a reliable numerical instability detector to ensure no numerical instabilities are present in the training data