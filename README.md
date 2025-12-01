# GPKA RL - REF4 Paper Implementation 

## Overview
This project implements a multi-agent reinforcement learning system for cooperative jamming decision-making based on the research paper "A cooperative jamming decision-making method based on multi-agent reinforcement learning" (REF-4). The system uses PPO (Proximal Policy Optimization) agents to control multiple jammers in an electromagnetic warfare scenario against radar systems.

## Recent Updates - Dual Antenna System Implementation

### 📡 Two-Antenna Radar System
The radar system has been enhanced with a dual antenna configuration based on **Equation (1)** from the reference paper:

#### Main Antenna (Search Antenna)
- **Function**: Continuous search operations
- **Scan Period**: 15 seconds for complete rotation
- **Operation**: Always active, implements PDF Equation (1) for beam direction
- **Purpose**: Detect new jammers and threats in the environment

#### TSW Antenna (Track, Search & Weapon)
- **Function**: Target lock and tracking operations
- **Scan Period**: 0.25 seconds per rotation (4 rotations per second)
- **Operation**: Activated only after jammer detection
- **Purpose**: High-precision tracking and engagement of detected jammers

### 🔧 Technical Implementation

#### Equation (1) Implementation
Both antennas implement the beam direction control formula from the reference paper:

θa = {
n × θm, tc ∈ [0, 1/4Ts]
θmax - n × θm, tc ∈ (1/4Ts, 1/2Ts]
-n × θm, tc ∈ (1/2Ts, 3/4Ts]
-(θmax - n × θm), tc ∈ (3/4Ts, Ts]
}

Where:
- `θm`: Main lobe width
- `θmax`: Scanning range
- `n = ⌊mod(t,Ts)/ta⌋`: Scan count
- `Ts`: Scanning period
- `tc`: Current time within cycle

#### Key Features
- **Dual Processing**: Both antennas operate independently with different scan rates
- **Smart Activation**: TSW antenna activates automatically upon jammer detection
- **Optimal Gain Selection**: System automatically selects the antenna with better target visibility
- **Backward Compatibility**: Maintains compatibility with existing `beam_direction` attribute

### 📋 Modified Files

#### `radar.py`
- Added dual antenna system with separate direction tracking
- Implemented Equation (1) for both antennas with different timing parameters
- Added TSW antenna activation logic
- Enhanced `get_antenna_gain_and_lobe()` to support antenna selection
- Maintained backward compatibility with `beam_direction` property

#### `multi_agent_jamming_env.py`
- Updated observation space from 4 to 6 dimensions per radar
- Enhanced jamming signal processing for dual antenna system
- Modified target positioning logic to use `main_antenna_direction`
- Updated rendering to display both antenna directions

#### Key Changes in Environment
```python
# Observation space per radar: [x, y, main_beam_dir, tsw_beam_dir, tsw_active, mode]
radar_obs_len = 6  # Increased from 4

# Enhanced jamming signal processing
def _process_jamming_signals(self, radar, actions):
    # Processes signals for both antennas
    # Selects optimal antenna based on gain
    # Tracks which antenna is used for each detection


🎯 System Behavior

Search Phase
    - Main antenna continuously scans (15-second periods)
    - Detects and tracks multiple potential threats
    - Maintains situational awareness

Engagement Phase
    - TSW antenna activates upon jammer detection
    - Rapid scanning (0.25-second periods) for precise tracking
    - Lock and track modes for engaged targets
    - Main antenna continues background surveillance

Adaptive Operation

    - Automatic antenna selection based on optimal gain
    - Real-time switching between antennas
    - Concurrent operation of both systems

📊 Performance Implications

Advantages
- Enhanced Detection: Dual antenna system improves target acquisition
- Rapid Engagement: TSW antenna provides fast lock-on capability
- Concurrent Operations: Simultaneous search and track capabilities
- Realistic Modeling: Matches real-world radar system behavior

Computational Considerations
- Increased observation space (4→6 dimensions per radar)
- Dual antenna calculations per radar update
- Enhanced memory requirements for training
- More complex state space for RL agents