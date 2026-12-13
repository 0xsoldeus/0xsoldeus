# Swarnava Mazumder · 0xsoldeus

I'm a Computer Science and Engineering undergraduate at KIIT in Bhubaneswar. I work on systems security and privacy. A question I keep coming back to is **what can a passing test still miss?**

## Systems security

[**Memory Corruption Lab**](https://github.com/0xsoldeus/memory-corruption-lab)  
I paired small C programs that fail with corrected versions so you can compare their sanitizer reports. The [heap walkthrough](https://github.com/0xsoldeus/memory-corruption-lab/blob/main/docs/heap-and-sanitizers.md) covers use-after-free, out-of-bounds access and signed integer overflow. GitHub Actions runs the tests and saves the diagnostics.

[**Enterprise Linux Security Lab**](https://github.com/0xsoldeus/enterprise_linux_security_lab)  
I used snapshots of RHEL 9 virtual machines to practice recovering from storage and service failures. In one exercise, I traced an Apache 403 error to SELinux file labels and restored the correct labels while keeping enforcement enabled.

## Privacy research

[**Do Genomic Privacy Audits Agree?**](https://github.com/0xsoldeus/genomic-privacy-audit-glm-privacy-vectors)  
When two privacy tests flag the same number of DNA sequences, do they flag the *same sequences*? I explored that question in a single-model pilot with 100 synthetic sequences. I wrote up [how I measured disagreement](https://github.com/0xsoldeus/genomic-privacy-audit-glm-privacy-vectors/blob/main/docs/02-mathematics.md) and which results still need an independent rerun.

## Cryptography

[**PQC for Learners**](https://github.com/0xsoldeus/pqc-for-learners)  
I put together Python notebooks for learning post-quantum cryptography, from the maths behind lattices to establishing a shared secret with ML-KEM and checking digital signatures with ML-DSA and SLH-DSA.
