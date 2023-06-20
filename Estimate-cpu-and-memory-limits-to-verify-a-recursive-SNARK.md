### Circuit size estimate
Gates operate directly on numbers in a prime field of order roughly $2^{256}$. 
A single Wasm instruction can be implemented in under 256 such gates or less. 

### Verification complexity

$\mu = 10 = 8 + 2$: 
- 8 is the $\log_2$ of the number of gates per circuit
- 2 is added slack for public input length (1 — it's just a hash) plus 1 just in case.

Consists of these components:
- verifier for a circuit proof
	- $O(\mu + \ell) · \mathbb{F}$ 
- accumulation scheme decider
	- $2^{\mu} · \mathbb{G}$ ($\mathbb{G}$ = (1 scalar multiplication + $\mu$ group additions)) or 
		- 1024 scalar multiplication PLUS
		- 1024 · 10 group additions

### Test results

A test written in [[Aiken]] shows the following resource consumption for a scripts comparable (in complexity) to accumulation scheme decider:
```
[mem: 31328901121, cpu: 14764650766094]
```

Current resource limits, set by protocol parameters, according to [CIP-28](https://github.com/cardano-foundation/CIPs/tree/master/CIP-0028) are:
```
"maxTxExUnits": { "exUnitsMem": 10000000, "exUnitsSteps": 10000000000 }
```

For our script to be able to run to completion, these limits need to be increased (with some room for error) by: 
- cpu — x2000,
- memory — x4000.

Script execution prices set by the same CIP are:
```
"executionPrices": { 
  "prSteps": { "numerator" : 721, "denominator" : 10000000}, 
  "prMem": { "numerator" : 577, "denominator" : 10000 } 
}
```

So, even if the limits are bumped, the cost of such computation will be enormous (total of 
₳2,872.208914):
- cpu: ₳1,064.531320
- mem: ₳1,807.677594

Therefore, the prices need to be cut accordingly: 
- cpu — x2000,
- memory — x4000.
