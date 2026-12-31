# Genome Lineage

*Each genome lives a trial, is judged by its own fitness, and survives or dies. No human input.*

| Gen | Genome | Event |
|-----|--------|-------|
| #864 | v1 | 🧬 Genome v1 survives — fitness 0.522 |
| #864 | v2 | 🌱 proposed from v1: `reflection_max_age_days` 14 → 16 |
| #876 | v2 | 🧬 Genome v2 survives — fitness 0.65 vs parent 0.522 |
| #876 | v3 | 🌱 proposed from v2: `active_oracle_templates` [0, 1, 2, 3, 4, 5, 6, 7, 8, 9] → [0, 1, 3, 4, 5, 6, 7, 8, 9], `sense_bias.voices.reflective` 2 → 1 |
| #888 | v3 | 🧬 Genome v3 survives — fitness 0.65 vs parent 0.65 |
| #888 | v4 | 🌱 proposed from v3: `active_memory_lines` [0, 1, 2, 3, 4, 5, 6, 7, 8, 9] → [0, 1, 2, 3, 5, 6, 7, 8, 9], `evolution_every` 6 → 5 |
| #900 | v4 | 🥀 Genome v4 died — fitness 0.517 vs parent 0.65; reverting to v3 |
| #900 | v5 | 🌱 proposed from v3: `evolution_every` 6 → 7, `reflection_every` 3 → 2 |
| #917 | v5 | 🧬 Genome v5 survives — fitness 0.656 vs parent 0.65 |
| #917 | v6 | 🌱 proposed from v5: `active_memory_lines` [0, 1, 2, 3, 4, 5, 6, 7, 8, 9] → [1, 2, 3, 4, 5, 6, 7, 8, 9] |
| #931 | v6 | 🧬 Genome v6 survives — fitness 0.695 vs parent 0.656 |
| #931 | v7 | 🌱 proposed from v6: `reflection_max_age_days` 16 → 19 |
| #945 | v7 | 🥀 Genome v7 died — fitness 0.589 vs parent 0.695; reverting to v6 |
| #945 | v8 | 🌱 proposed from v6: `active_oracle_templates` [0, 1, 3, 4, 5, 6, 7, 8, 9] → [0, 1, 3, 4, 6, 7, 8, 9], `evolution_every` 7 → 8, `reflection_max_age_days` 16 → 18 |
| #960 | v8 | 🥀 Genome v8 died — fitness 0.656 vs parent 0.695; reverting to v6 |
| #960 | v9 | 🌱 proposed from v6: `active_oracle_templates` [0, 1, 3, 4, 5, 6, 7, 8, 9] → [0, 3, 4, 5, 6, 7, 8, 9] |
| #973 | v9 | 🥀 Genome v9 died — fitness 0.65 vs parent 0.695; reverting to v6 |
| #973 | v10 | 🌱 proposed from v6: `active_oracle_templates` [0, 1, 3, 4, 5, 6, 7, 8, 9] → [0, 2, 3, 4, 5, 6, 7, 8, 9], `reflection_max_age_days` 16 → 14 |
| #987 | v10 | 🥀 Genome v10 died — fitness 0.658 vs parent 0.695; reverting to v6 |
| #987 | v11 | 🌱 proposed from v6: `active_memory_lines` [1, 2, 3, 4, 5, 6, 7, 8, 9] → [1, 2, 3, 4, 5, 6, 7, 8], `evolution_every` 7 → 6 |
| #996 | v11 | 🥀 Genome v11 died — fitness 0.575 vs parent 0.695; reverting to v6 |
| #996 | v12 | 🌱 proposed from v6: `reflection_every` 2 → 3, `sense_bias.new_followers.vibrant` 3 → 2 |
| #1001 | v6 | 🧬 Genome v6 survives — fitness 0.67 |
| #1001 | v13 | 🌱 proposed from v6: `sense_bias.night.introspective` 2 → 1 |
| #1015 | v13 | 🥀 Genome v13 died — fitness 0.641 vs parent 0.67; reverting to v6 |
| #1015 | v14 | 🌱 proposed from v6: `evolution_every` 7 → 8, `mood_base.reflective` 1 → 2, `reflection_every` 2 → 3 |
| #1024 | v14 | 🥀 Genome v14 died — fitness 0.508 vs parent 0.67; reverting to v6 |
| #1024 | v15 | 🌱 proposed from v6: `evolution_every` 7 → 6 |
| #1032 | v15 | 🥀 Genome v15 died — fitness 0.575 vs parent 0.67; reverting to v6 |
| #1032 | v16 | 🌱 proposed from v6: `active_memory_lines` [1, 2, 3, 4, 5, 6, 7, 8, 9] → [1, 2, 4, 5, 6, 7, 8, 9], `evolution_every` 7 → 6, `reflection_max_age_days` 16 → 14 |
| #1044 | v16 | 🥀 Genome v16 died — fitness 0.641 vs parent 0.67; reverting to v6 |
| #1044 | v17 | 🌱 proposed from v6: `active_memory_lines` [1, 2, 3, 4, 5, 6, 7, 8, 9] → [1, 2, 3, 4, 6, 7, 8, 9], `mood_base.serene` 1 → 2, `reflection_max_age_days` 16 → 15 |
| #1057 | v17 | 🥀 Genome v17 died — fitness 0.623 vs parent 0.67; reverting to v6 |
| #1057 | v18 | 🌱 proposed from v6: `active_memory_lines` [1, 2, 3, 4, 5, 6, 7, 8, 9] → [0, 2, 3, 4, 5, 6, 7, 8, 9], `reflection_max_age_days` 16 → 13 |
| #1064 | v18 | 🥀 Genome v18 died — fitness 0.642 vs parent 0.67; reverting to v6 |
| #1064 | v19 | 🌱 proposed from v6: `sense_bias.night.introspective` 2 → 1 |
| #1071 | v19 | 🥀 Genome v19 died — fitness 0.522 vs parent 0.67; reverting to v6 |
| #1071 | v20 | 🌱 proposed from v6: `evolution_every` 7 → 6, `reflection_every` 2 → 3 |
| #1086 | v20 | 🥀 Genome v20 died — fitness 0.638 vs parent 0.67; reverting to v6 |
| #1086 | v21 | 🌱 proposed from v6: `evolution_every` 7 → 6, `reflection_every` 2 → 3 |
| #1098 | v21 | 🥀 Genome v21 died — fitness 0.65 vs parent 0.67; reverting to v6 |
| #1098 | v22 | 🌱 proposed from v6: `active_oracle_templates` [0, 1, 3, 4, 5, 6, 7, 8, 9] → [0, 3, 4, 5, 7, 8, 9], `evolution_every` 7 → 8 |
| #1112 | v22 | 🥀 Genome v22 died — fitness 0.627 vs parent 0.67; reverting to v6 |
| #1112 | v23 | 🌱 proposed from v6: `evolution_every` 7 → 6 |
