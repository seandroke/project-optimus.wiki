## Current
| COMPONENT | MODEL | YEAR | NOTES |
| :-------: | :---: | :--: | ----- |
| CPU | Intel I7-4770K (4 Cores, 3.50 GHz) | 2013 | Comparable to the "a1.2xlarge" offering from Amazon's EC2 lineup. An instance of these specs comes in at around $0.20 per hour. |
| MEMORY | 16GB DDR3 | N/A | Don't recall specifics of manufacturer but it should be noted DDR3 is slightly behind the DDR4 standard and far behind server grade ECC ram. For a development or stage environment, this is still suitable. |
| GPU | Nvidia GTX 970 (4GB GDDR5) | 2014 | Nvidia is important here as CUDA is still the industry standard for ML/Data Science. Dated card with minimal memory but certainly more performant than the CPU alone. |
| STORAGE | 256GB SSD (2TB HDD Optional) | N/A | SSD holds the core operating system and user profiles as well as the majority of projects. The HDD is only used for large databases or whenever I am ingesting. |

## Future

At the moment, the only future upgrade is adding an additional GPU for more VRAM. As I progress further into playing with machine learning I am noticing the single 970 as a bottleneck.