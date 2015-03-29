## Core functionality
- [ ] Use portsf for audio functionality
- [ ] Allow multi-wavs to be split into mono or stereo wav files
- [ ] Allow multiple mono wavs (of the same length - i.e. recorded at the same time) to be combined into a single multi-wav file
- [ ] Combine two mono files into a stereo file (just an extension of the above point really)
- [ ] Enable conversion between file types supported by portsf

## Renamey things
- [ ] When splitting multi-wavs, name resulting files sequentially
- [ ] Allow custom starting number for sequential numbering
- [ ] Allow user to specify project name (the 'base' filename) to which sequential numbers will be appended
  - [ ] Default: take input filename (**but** need to be careful here to make sure we don't end up writing over stuff)