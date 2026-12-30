<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header-light.svg" width="100%" alt="Diego Bruno, computer engineer. LLM post-training, GPU computing, industrial security.">
</picture>

I train and evaluate language models, and I like knowing what happens underneath: how much energy a run
takes, why a kernel is slow, what an attacker could do with an exposed controller.

During an 8-month research internship at i3S / CNRS I fine-tuned four open-weight models, built the
evaluation pipeline and presented the results at a workshop of ECML PKDD 2026.

**Open to new opportunities.**

[LinkedIn](https://www.linkedin.com/in/diebru) &nbsp;|&nbsp;
[Paper](https://hal.science/hal-05842150/) &nbsp;|&nbsp;
[Models on Hugging Face](https://huggingface.co/greenaisub)

## Research

**[Characterizing the Accuracy-Energy Trade-off of Compressed Chain-of-Thought in LLMs](https://github.com/diebru/greenaisubmission)**
<br>GREENAI Workshop, ECML PKDD 2026, Naples

Models that reason step by step write long chains of thought, and every token costs energy. We fine-tuned
Qwen2.5 (3B, 7B, 14B) and Llama 3.1 8B to reason at a chosen length, then measured what is saved and what is
lost.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/results-dark.svg">
  <img src="assets/results-light.svg" width="100%" alt="With half of the reasoning, Qwen2.5-14B uses 31% less GPU energy on BoolQ (accuracy +1.5 points), 44% less on PIQA (+2.7), 45% less on GSM8K (-5.1) and 53% less on MATH-500 (-14.2).">
</picture>

The code, the 20 LoRA adapters and all the measurements are public.

## Projects

| Project | In short | Built with |
|---|---|---|
| [**GDAL interpolation on GPU**](https://github.com/diebru/progetto_SDM_idw) | From 8.7 s on one CPU thread to 6.7 ms on an RTX A6000, about 1300x, with the output checked against GDAL | CUDA, C, Nsight Compute |
| [**Cold chain OT testbed**](https://github.com/diebru/cold-chain-ot-testbed) | A simulated refrigeration plant for security tests: controllers, supervisor, alarms, a threat model and three attack scenarios. In progress | Python, Modbus/TCP, MQTT, Docker |
| [**Cargo service**](https://github.com/diebru/cargoservice-distributed-system) | A robot that loads containers into a ship's hold. Team of three: I worked on the hold model, the sonar and LED on Raspberry Pi, and the tests | Kotlin, Java, MQTT |
| [**Redundant sensor voter**](https://github.com/diebru/redundant-sensor-voter) | Majority voting that masks faulty aircraft sensors: no missed deadline in 209,349 real-time activations | C++20, Linux, CMake |
| [**COVID-19 in Italy**](https://github.com/diebru/covid-italy-database) | A normalised and tested database of the first wave, moved from Oracle to PostgreSQL | SQL, PL/pgSQL, PL/SQL |

## Tools

**Languages** &nbsp; Python, C, C++, CUDA, SQL, Java, Kotlin
<br>**Language models** &nbsp; PyTorch, Transformers, PEFT, LLaMA-Factory, vLLM
<br>**Systems** &nbsp; Linux, Docker, Git, GitHub Actions, Nsight Compute, Raspberry Pi
<br>**Industrial security** &nbsp; Modbus/TCP, MQTT, threat modeling, MITRE ATT&CK for ICS

## Education

MSc in Computer Engineering, University of Bologna (expected March 2027), with an Erasmus year at Université
Côte d'Azur. BSc in Computer Engineering, University of Naples Federico II.
