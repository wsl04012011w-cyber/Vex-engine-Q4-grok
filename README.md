# Vex Engine — Q4 research + Galaxy A36 benchmark app

Repositório experimental para medir e otimizar caminhos de inferência **Q4** no llama.cpp, usando como referência o Samsung Galaxy A36 5G (Snapdragon 6 Gen 3, ARM64).

## Conteúdo

- `llama.cpp/`: engine e kernels nativos
- `app/`: aplicativo Android de benchmark (JNI + UI)

## Estado atual (baseline Q4)

O preset estável de controle está ativo:

| Flag | Valor |
|---|---|
| `GGML_CPU_KLEIDIAI` | ON |
| `GGML_CPU_REPACK` | ON |
| `VEX_Q4_EXPERIMENT` | OFF |
| `VEX_Q8_EXPERIMENT` | OFF |
| `VEX_GGML_POLL` | 50 (default de build) |
| Target | `armv8.2-a+fp16+dotprod` + `-mtune=cortex-a78` |

Esse é o **controle** para os primeiros benches Q4. Depois comparamos contra builds experimentais (`VEX_Q4_EXPERIMENT=ON`) que isolam o path genérico ARM.

## Gerar o APK

1. Actions → **Build Vex Engine & Galaxy A36 Benchmark App**
2. Baixe o artefato `vex-engine-a36-q4-control-arm64`
3. Instale no A36 e rode o benchmark com um GGUF Q4

## Plano de bench Q4 (primeira rodada)

Use o **mesmo aparelho, mesma temperatura e mesma ordem** sempre que possível.

### Modelo sugerido
Comece com **Gemma-3-1B Q4_0** (ou Q4_K_M se já tiver). Não misture quant na mesma série.

### Config de controle
| Parâmetro | Valor |
|---|---|
| Threads | 4T P-cores |
| ubatch | 256 |
| Repack | **Forçar Repack** |
| KV Q8 | OFF |
| Prompt / Gen | 128 / 64 (mesmo do Q8) |

### O que medir
1. Prefill tok/s
2. Decode tok/s
3. Load ms
4. RAM before → after

Faça **≥3 runs** e use a **mediana**, não o melhor outlier.

### Depois do baseline
1. Comparar Auto vs Force Repack
2. Poll 1 / 4 / 50 (se quiser APKs extras)
3. Build `VEX_Q4_EXPERIMENT=ON` para medir quanto o KleidiAI está entregando no Q4
4. Só então partir para Q4_K_M / ajustes de kernel

## Variáveis de build

| Variável | Valores | Efeito |
|---|---|---|
| `VEX_Q4_EXPERIMENT` | OFF (default) / ON | OFF = controle KleidiAI+Repack; ON = isola path genérico Q4 |
| `VEX_Q8_EXPERIMENT` | OFF / ON | Isola path genérico Q8 (não use junto com Q4 experiment) |
| `VEX_Q8_UNROLL` | 2 / 4 / 8 | Unroll do kernel experimental Q8 |
| `VEX_GGML_POLL` | 0 / 1 / 4 / 50 | Busy-poll do threadpool |

## Referência histórica Q8 (não misturar)

Pico anterior no mesmo hardware com Q8_0 + Force Repack:

| Prefill | Decode |
|---:|---:|
| 192.1 | 13.15 |

Esses números são só referência de capacidade do chip. Resultados Q4 devem ser documentados separadamente.

## Checkpoint Q8 original

https://github.com/wsl04012011w-cyber/Vex-engine-checkpoint

Não copie resultados Q4 para a documentação de recordes Q8.
