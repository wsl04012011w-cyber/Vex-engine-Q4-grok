# Vex Engine — Checkpoint de desempenho

> **Snapshot importado e conferido.** O código-fonte completo desta engine foi copiado da branch [import/optimizer-a36-20261206](https://github.com/wsl04012011w-cyber/Vex-Engine.cpp/tree/import/optimizer-a36-20261206), fixado no commit de origem `2cdebb5b5199e0b9f663a73ce1364405a13f22f3`. A branch [`snapshot/q8-record-breaker-20261208`](https://github.com/wsl04012011w-cyber/Vex-engine-checkpoint/tree/snapshot/q8-record-breaker-20261208) preserva o commit de importação `5af2634ad348f75205f9a6e48e4fd52191f7bf82` como referência.

## Objetivo

Manter uma versão de referência do llama.cpp otimizada para CPU ARM64 em dispositivos Snapdragon, com foco em desempenho de decode e prefill usando pesos Q8_0, sem reduzir a quantização do modelo.

O desenvolvimento e os benchmarks foram feitos principalmente no Samsung Galaxy A36 5G:
- SoC: Snapdragon 6 Gen 3
- CPU: ARM64, arquitetura configurada como `armv8.2-a+fp16+dotprod`
- GPU: Adreno 710 (não utilizada neste preset)
- Sistema: Android
- Modelo de referência: Gemma 3 1B IT Q8_0 GGUF

## Resultado medido

No conjunto de medições enviado pelo usuário, usando a mesma configuração FORCE_REPACK em quatro execuções consecutivas:

| Execução | Prefill (tok/s) | Decode (tok/s) |
|---|---:|---:|
| 1 | 169.095 | 12.8051 |
| 2 | 189.298 | 13.1535 |
| 3 | 192.102 | 12.8469 |
| 4 | 188.471 | 11.9423 |

**Melhor resultado observado:** 192.102 tok/s de prefill e 13.1535 tok/s de decode.

Esses números são medições de um dispositivo e de um modelo específicos, não uma garantia para outros aparelhos, modelos ou versões. Frequência, temperatura, memória disponível e estado do sistema podem alterar os resultados.

## Preset recomendado — perfil de referência

Para reproduzir o perfil que atingiu os melhores resultados:

| Parâmetro | Valor |
|---|---|
| Modelo de teste | Gemma 3 1B IT Q8_0 GGUF |
| Threads | 4 |
| Afinidade | P-cores fixados (`pinPCores=true`) |
| Batch | 256 |
| Ubatch | 256 |
| KV cache Q8 | Desligado (`quantKvQ8=false`, K/V em F16) |
| Repack | FORCE_REPACK (`repackMode=1`) |
| GPU layers | 0 (CPU) |
| MMAP | Ativo (`LLAMA_LOAD_MODE_MMAP`) |
| Flash Attention | Habilitado |
| Contexto criado pelo runner | prompt + geração + 64 tokens, mínimo 256 |
| KleidiAI Q8_0 | Ativo; não contornar o dispatch |
| Q8 DotProd experimental | Desligado (`VEX_Q8_EXPERIMENT=OFF`) |
| Unroll experimental | 4 como valor de build, sem substituir o caminho KleidiAI |
| Threadpool poll | Valor compilado pelo preset/runner; conferir o log da build |

**Importante:** `FORCE_REPACK` é uma opção de runtime implementada no runner JNI via `LLAMA_CPU_REPACK_FORCE=1`. Não confundir com simplesmente compilar `GGML_CPU_REPACK=ON`. O runner usa mmap para abrir o GGUF, enquanto o modo de repack controla a estratégia de pesos da CPU.

## Configuração de compilação ARM64

A configuração do runner para Android usa:
- Release com `-O3`
- `-mtune=cortex-a78`
- `armv8.2-a+fp16+dotprod`
- KleidiAI habilitado (`GGML_CPU_KLEIDIAI=ON`)
- CPU Repack habilitado (`GGML_CPU_REPACK=ON`)
- OpenMP desligado
- OpenCL e Vulkan desligados neste preset CPU
- NDK Android, ABI `arm64-v8a`

O threadpool ggml é criado e anexado ao contexto de inferência para decode, e liberado ao final da execução. O runner também ativa Flash Attention.

## Integração em outro aplicativo

A integração deve tratar a engine como backend fixo. O aplicativo consumidor não deve precisar alterar kernels, flags CMake, dispatch de CPU ou código JNI para cada modelo.

Exponha somente os parâmetros que realmente variam por modelo ou sessão:
- Caminho/URI do arquivo GGUF
- Tamanho do contexto (`n_ctx`)
- Limite de tokens de geração
- Parâmetros de amostragem (temperature, top-k, top-p, min-p, repeat penalty etc.)
- System prompt e mensagens da conversa

O perfil de execução (threads, afinidade, batch/ubatch, repack, KV cache e backend) deve permanecer definido pela configuração validada da engine, com possibilidade de ajuste pelo integrador apenas se o dispositivo exigir. Não force os mesmos valores de contexto em todos os modelos: contexto e parâmetros de geração devem ser selecionados conforme a arquitetura do modelo e a memória disponível.

## Como reproduzir o benchmark

1. Use a mesma build da engine e o mesmo arquivo GGUF Q8_0.
2. Configure 4 threads, P-core pinning, batch/ubatch 256, KV Q8 desligado e FORCE_REPACK.
3. Execute várias rodadas, sem alterar a configuração.
4. Registre prefill e decode separadamente, além de load time, memória disponível e temperatura/frequência quando possível.
5. Compare medianas de pelo menos três execuções; não promova uma alteração com base apenas no melhor resultado isolado.

## Fonte do código

- Repositório de desenvolvimento: https://github.com/wsl04012011w-cyber/Vex-Engine.cpp
- Branch com o trabalho de otimização: https://github.com/wsl04012011w-cyber/Vex-Engine.cpp/tree/import/optimizer-a36-20261206
- Runner JNI: `app/src/main/cpp/a36_test_runner_jni.cpp`
- Configuração CMake do runner: `app/src/main/cpp/CMakeLists.txt`
- Workflow Android: `.github/workflows/build-a36-test-app.yml`

## Limitações conhecidas

- O preset documentado é CPU-only; não anuncia aceleração Adreno/OpenCL.
- O resultado depende de modelo, quantização, contexto, RAM, temperatura e implementação do dispositivo.
- Um build bem-sucedido não comprova sozinho desempenho ou estabilidade em outro aplicativo.
- Antes de distribuir uma integração, compile e teste o backend no app consumidor e valide a carga de GGUF, streaming, cancelamento, liberação de contexto e estabilidade de memória.
