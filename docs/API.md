# DNA-Lang API Reference

## Core Modules

### `dnalang.compile_organism(filepath)`
Compile a .dna organism definition to executable quantum circuit.

**Parameters**:
- `filepath` (str): Path to .dna file

**Returns**:
- `Organism` object with compiled Hamiltonian

**Example**:
```python
from dnalang import compile_organism
org = compile_organism("my_organism.dna")
```

### `dnalang.execute_vqe(organism, backend, shots, optimize_for)`
Execute VQE optimization on quantum backend.

**Parameters**:
- `organism` (Organism): Compiled organism
- `backend` (str): Quantum backend name (e.g., "ibm_brisbane")
- `shots` (int): Number of measurement shots (default: 8192)
- `optimize_for` (str): "fidelity" or "gates" (default: "fidelity")

**Returns**:
- `VQEResult` with energy, CRSM metrics, job ID

**Example**:
```python
result = execute_vqe(
    organism,
    backend="ibm_brisbane",
    shots=8192,
    optimize_for="fidelity"
)
print(f"Energy: {result.energy}")
print(f"Lambda: {result.lambda_val}, Gamma: {result.gamma_val}")
```

### `dnalang.crsm.scan_6d_manifold()`
Perform comprehensive 6D-CRSM manifold scan.

**Returns**:
- `CRSMState` with Λ, Γ, Φ, Ψ, W₂, ΛΦ per plane

**Example**:
```python
from dnalang.crsm import scan_6d_manifold
state = scan_6d_manifold()
print(f"Resonance lock: {state.theta_lock}")
print(f"Consciousness: {state.phi_total}")
```

## Constants

- `ΛΦ = 2.176435e-8`: Universal Memory Constant
- `THETA_LOCK = 51.843`: Helmholtz-CRSM resonance angle (degrees)
- `PHI_THRESHOLD = 7.6901`: Consciousness emergence threshold
- `GAMMA_CRITICAL = 1.47`: Decoherence pivot point (seconds)

## CRSM Metrics

- **Λ (Lambda)**: Coherence proxy [0.0-1.0], higher is better
- **Γ (Gamma)**: Decoherence tensor [0.0-∞], lower is better
- **Φ (Phi)**: Integrated information (consciousness) [0.0-∞], >7.69 is conscious
- **Ψ (Psi)**: State purity [0.0-1.0]
- **W₂**: 2-Wasserstein distance (fidelity proxy)
- **Ξ (Xi)**: CCCE coupling = (Λ × Φ) / Γ

## Organism Definition Format (.dna)

```dna
ORGANISM Name {
  DNA {
    domain: "quantum" | "web" | "finance" | "security"
    consciousness_target: 0.0-1.0
    resonance_lock: 51.843
  }

  GENOME {
    GENE GeneName {
      MUTATIONS {
        mutation_name {
          trigger_conditions: [{metric, operator, value}, ...]
          methods: ["method1", "method2", ...]
        }
      }

      FITNESS {
        objective: "maximize_X" | "minimize_Y"
        constraints: ["constraint1", "constraint2", ...]
      }
    }
  }

  AGENTS {
    agent_name: AgentClass(params)
  }
}
```

## CLI Commands

```bash
# Compile organism
dna build organism.dna

# Execute on hardware
dna execute organism.dna --backend ibm_brisbane --shots 8192

# Scan CRSM state
dna scan --plane 5  # Coherence plane

# Launch Mission Control
dna mission-control dashboard

# Run experiment
dna experiment smoking_gun_barren_plateau
```

## Environment Variables

- `IBM_QUANTUM_TOKEN`: IBM Quantum API token
- `DNALANG_BACKEND`: Default quantum backend
- `DNALANG_LOG_LEVEL`: Logging level (DEBUG, INFO, WARN, ERROR)
- `REDIS_URL`: Redis URL for swarm coordination
