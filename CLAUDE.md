# Butterworth Filter Calculator - Technical Documentation

## Project Overview

This project provides a Python-based calculator for designing Butterworth filters with arbitrary order. It computes component values (inductors and capacitors) for various filter types using symbolic mathematics via SymPy.

## Key Features

- **Filter Types**: LPF (Low-Pass), HPF (High-Pass), BPF (Band-Pass), BEF (Band-Elimination)
- **Arbitrary Order**: Supports filters of any order (tested up to 1000th order)
- **Calculation Modes**: Fast (approximate) and Precise (symbolic/exact)
- **Circuit Topologies**: R-∞ type and 0-R type
- **LaTeX Output**: Transfer function and component values in LaTeX format

## Technical Implementation

### Core Algorithm

1. **Transfer Function Derivation** (`calc_1_Fs`)
   - Calculates poles in the s-plane for Butterworth filter
   - Poles are at: θ = (n-1+2i)π/(2n) for i=0,1,...,2n-1
   - Selects only left-half plane poles for stability
   - Constructs transfer function: F(s) = ∏(s - p_i)

2. **Continued Fraction Expansion** (`CFE`)
   - Separates transfer function into even and odd parts
   - Performs continued fraction expansion to extract component values
   - Each quotient represents an impedance component (L or C)

3. **Frequency Transformation**
   - LPF: `changefreq_LPF` - Scales normalized values to desired cutoff
   - HPF: `changefreq_HPF` - LPF to HPF transformation (s → 1/s)
   - BPF: `changefreq_BPF` - LPF to BPF transformation (s → (s²+ω₀²)/(s·BW))
   - BEF: `changefreq_BEF` - LPF to BEF transformation

### Code Structure

```
butterworth_calc.py
├── Input Functions (lines 4-59)
│   ├── get_int_input()         - Bounded integer input
│   ├── get_positiveint_input() - Positive integer input
│   ├── get_float_input()       - Positive float input
│   └── get_2float_input()      - Two ordered float inputs
│
├── Core Calculation (lines 61-102)
│   ├── calc_1_Fs()             - Transfer function derivation
│   └── CFE()                   - Continued fraction expansion
│
├── Frequency Transformation (lines 104-148)
│   ├── changefreq_LPF()        - LPF frequency scaling
│   ├── changefreq_HPF()        - HPF transformation
│   ├── changefreq_BPF()        - BPF transformation
│   └── changefreq_BEF()        - BEF transformation
│
├── Output Functions (lines 150-205)
│   ├── getunit()               - Determine first element type
│   ├── print_n_curcuits()      - LPF/HPF output
│   ├── print_2n_curcuits()     - BPF/BEF output
│   ├── print_n_curcuits_latex()  - LPF/HPF LaTeX output
│   └── print_2n_curcuits_latex() - BPF/BEF LaTeX output
│
└── Main Execution (lines 207-264)
    - Interactive user input
    - Calculation and transformation
    - Result output
```

### Mathematical Background

**Butterworth Filter Properties:**
- Maximally flat magnitude response in passband
- No ripple in passband or stopband
- -3dB at cutoff frequency
- Roll-off: -20n dB/decade (n = filter order)

**Pole Locations:**
- Distributed evenly on left half of unit circle in s-plane
- For nth-order filter: n poles at angles (2k+n-1)π/(2n), k=0,1,...,n-1

**Normalized Components:**
- Cutoff frequency: ωc = 1 rad/s
- Terminating resistance: R = 1 Ω
- Can be scaled to any frequency and impedance

## Dependencies

- `sympy`: For symbolic mathematics and exact calculations
- No other external dependencies required

## Calculation Modes

### Fast Mode (fastcalc = 1)
- Uses π ≈ 3.1415926535
- Guaranteed to complete for any order
- Faster computation
- Slight numerical approximation

### Precise Mode (fastcalc = 2)
- Uses symbolic π (sp.pi)
- Exact symbolic results
- May hang for certain orders (e.g., 7th order observed)
- Slower computation but mathematically exact

## Circuit Topologies

### R-∞ Type (Cmode = 1)
- Input impedance: R (finite)
- Output impedance: ∞ (open)
- Components numbered from input side

### 0-R Type (Cmode = 2)
- Input impedance: 0 (short)
- Output impedance: R (finite)
- Components numbered from output side

## Implementation Notes

### Component Arrangement

**LPF:**
- Inductors: Series
- Capacitors: Parallel

**HPF:**
- Inductors: Parallel
- Capacitors: Series

**BPF/BEF:**
- Each LPF element becomes LC pair
- Series/parallel determined by element position
- Total components: 2n (double the order)

### Error Handling

- Input validation for all user inputs
- Range checking for integer inputs
- Positive value enforcement for frequencies and resistance
- Ordered input validation for BPF/BEF cutoff frequencies

## Future Enhancement Ideas

1. **GUI Interface**: Add graphical interface for easier use
2. **Frequency Response Plot**: Visualize magnitude and phase response
3. **Schematic Generation**: Auto-generate circuit diagrams
4. **Component Tolerance**: Consider real-world component tolerances
5. **Other Filter Types**: Add Chebyshev, Bessel, Elliptic filters
6. **Batch Processing**: Process multiple filter specifications at once
7. **Export Formats**: Support for SPICE netlist, JSON, CSV output
8. **Optimization**: Improve performance for precise mode high-order filters

## Known Issues

- Precise mode may hang for certain orders (7th order confirmed)
- No component availability checking (may calculate impractical values)
- Terminal-only interface (no GUI)

## Design Patterns Used

1. **Input Validation Pattern**: Centralized input validation functions
2. **Strategy Pattern**: Different transformation strategies for filter types
3. **Template Method**: Consistent output format across filter types

## Testing Recommendations

- Unit tests for pole calculation
- Validation against known filter tables
- Edge case testing (very high orders, extreme frequencies)
- Cross-validation with circuit simulation tools (LTspice, QUCS)

---

*This documentation is intended for AI assistants and developers working on the project.*
