### ProtoStar: Generic Efficient Accumulation/Folding for Special Sound Protocols
by [[Benedikt Bünz]], [[Binyi Chen]]
https://eprint.iacr.org/2023/620

---
2 main research questions: 
- Is there a general recipe for accumulation/folding schemes? 
- Can an accumulation scheme be built to prove computations running in a modern VM (EVM, Wasm, RISC-V), with support for multiple circuits, high-degree, and lookup gates? 

##### 4 steps to construct an IVC:
1. Commit the prover messages in a homomorphic commitment (e.g. Pedersen commitment). 
2. Apply Fiat-Shamir transform to yield a secure NARK. 
3. Build a simple accumulation scheme that samples a random challenge $\alpha$ and takes a linear combination between the current accumulator and the new NARK. 
4. Apply the IVC compilation from [[PCD Without Succinct Arguments]]. 


- compiler from special-sound protocols to NARKs in Section 3
	- accumulation scheme for the compiled NARK verifier in Section 3.4
- special-sound protocols for Plonkup circuit-satisfiability relations in Section 5
- support non-uniform computation in Section 6

" $(2k−1)$-move special-sound protocols" refers to $k$ prover messages, $k−1$ challenges
