# Magnolia

Recordings of speech made in noisy environments are hard to extract information from, but signal processing techniques show some promise in removing or mitigating certain sources of noise. We will focus on three independent problems. These are:

1. Removing a source (whose location is static) that is dynamic and loud. [**Source Removal Details**](sourceremove.md)
2. Multiple moving sources (i.e., the channel changes with time) [**Moving Sources Details**](Moving Sources)
3. Standoff distance acoustic enhancement (dynamic gain adjustment in low SNR) [**Standoff Distance**](standoff.md)

The resulting algorithms of interest will be a mix of ICA and simulated beamforming methods.

## Dataset and Collection

Sampling rate at 48kHz, but we can apply anti-aliasing and subsampling to simulate lower rate capture devices. Microphones are omnidirectional. 

Necessary equipment:
- Microphone
  - LAV microphones (lapel)
  - Omni-directional microphones
  - Vesper microphones and microphone arrays
- Audio interface board, XR-18

## Collaboration Efforts

- **Microphone Equipment**
  - Lab41 POC: Abhinav Ganesh
  - [Vesper](mailto:vesper@vesper.com)
  - GELB Music (Redwood City) [Riley Bradley](mailto:riley@gelbmusic.com), 650-365-8878
  - [Notes from Meetings](micequipment.md)
- **Acoustic Modeling**
  - Lab41 POC: Patrick Callier
  - [Doug James](mailto:djames@stanford.edu) at Stanford.
  - [Notes from Meetings](acousticmodel.md)
- **Algorithm Help**
  - Lab41 POC: Karl Ni
  - [Arlo Faria](mailto:arlo@remeeting.com) at Re-Meeting.
  - [Notes from Meetings](algorithmhelp.md)

## Algorithms and Software

This project will be primarily an analysis of cost functions (in supervised and unsupervised settings) that can be used in order to denoise and isolate signals.

### Approaches and Exercises

Each teammate will focus on independent research, though work will depend intimately on techniques that are jointly derived. At the end of the challenge, each teammate will write a technical report to include review materials gleaned from the below subsection.

### Educational Materials

In addition to independent research, each week, we'll be entertaining implementations from scratch in order to have better control over our software and have a better understanding of the approaches. Each week, we'll have educational sessions focused on the following topics in the context of acoustic signal processing and acoustic machine learning.

| Week Number | General Approach | Specific Implementations |
|:---:|:---:|---|
| [**1, 2, and 3**](Weeks-1-to-3) | **Supervised Cost Functions** | <ul><li>Inverse Problem</li><li>Gradient Descent</li><li>Backpropagation</li></ul>|
| [**4 and 5**](Weeks-4-to-5) | **Unsupervised Cost Functions** | <ul><li>ICA and variants (e.g., RICA)</li><li>Beamforming</li></ul>|
| [**6 and 7**](Weeks-6-to-7) |  | <ul><li>Deep ICA</li><li>GANs with ICA Cost</li></ul>|
| [**8 and 9**](Weeks-8-to-9) | **Recurrent Methods** | <ul><li>CLDNNs (Sainath et al)</li><li>LSTM+RICA Cost</li></ul>|
