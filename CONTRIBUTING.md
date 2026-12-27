# Guia de Contribuição

Este guia define o contrato arquitetural para adicionar novos algoritmos de
ruído ao `godot-procedural-noise` (como **Simplex Noise**, Worley, Value Noise,
entre outros), aproveitando toda a infraestrutura já pronta em `src/common/`.

## 1. Estrutura de diretórios esperada

Crie uma subpasta para o algoritmo dentro de `src/noises/` usando `snake_case`:

```text
src/
├─ common/                       # infraestrutura compartilhada (não duplicar)
│  ├─ noise_base.{hpp,cpp}       # classe base abstrata (Resource)
│  ├─ fractal.hpp                # calculate_fractal<F>() em STL puro
│  └─ permutation_table.hpp      # PermutationTable (512 entradas, mt19937_64)
└─ noises/
   ├─ perlin/                    # referência existente
   │  ├─ perlin_core.hpp
   │  └─ perlin_noise.{hpp,cpp}
   └─ <algoritmo>/               # ex.: simplex/
      ├─ <algoritmo>_core.hpp    # núcleo matemático puro (header-only)
      └─ <algoritmo>_noise.{hpp,cpp}  # wrapper GDExtension (final)
```

### Regras do núcleo (`<algoritmo>_core.hpp`)

- **100% STL C++17 (header-only):** é **proibido** incluir qualquer cabeçalho
  de `godot-cpp`. Isso permite compilar e testar a matemática em segundos sem
  a engine (`tests/` e `benchmark/`).
- **Precisão `double` ponta a ponta:** evite `static_cast<float>` em cálculos
  internos de piso, parte fracionária, gradientes e interpolação.
- **Coordenadas grandes:** use `std::floor` + `int64_t` antes de máscaras de
  tabela (`& 255` ou `& 511`) para evitar *Undefined Behavior* acima de
  `INT_MAX`.
- **Reuso:** reutilize `common/permutation_table.hpp` sempre que o algoritmo
  depender de uma tabela de permutação embaralhada por semente.
- **Interface mínima sugerida:**
  - `set_seed(int64_t p_seed)`
  - `int64_t get_seed() const`
  - `double calculate_2d(double x, double y) const`
  - `double calculate_3d(double x, double y, double z) const`

## 2. Contrato mínimo da `NoiseBase`

A subclasse `<Algoritmo>Noise` (por exemplo, `SimplexNoise`) deve herdar de
`NoiseBase` como `final` e sobrescrever apenas **4 métodos**:

```cpp
class SimplexNoise final : public NoiseBase {
    GDCLASS(SimplexNoise, NoiseBase)

private:
    SimplexCore _core;

protected:
    static void _bind_methods();
    void apply_seed(int64_t p_seed) override;

public:
    SimplexNoise() = default;
    ~SimplexNoise() = default;

    int64_t get_seed() const override;
    double get_noise_2d(double x, double y) const override;
    double get_noise_3d(double x, double y, double z) const override;
};
```

A subclasse implementa **somente uma oitava** (`get_noise_2d` e
`get_noise_3d`). Ao herdar de `NoiseBase`, ela ganha automaticamente:

- propriedades `seed`, `octaves`, `persistence`, `lacunarity`,
  `weighted_strength` e `fractal_type`;
- emissão segura do sinal `changed` via idioma NVI (`set_seed` chama
  `apply_seed` apenas quando a semente muda);
- `randomize_seed()`;
- `get_fractal_noise_2d` e `get_fractal_noise_3d` (FBM, Ridged e Billow);
- as 6 APIs em lote paralelizadas com OpenMP (`get_fbm_image_data`,
  `get_fbm_volume_data`, `get_heightmap_data`, `get_terrain_mesh_arrays`,
  `get_solid_voxels` e `get_solid_voxel_transforms`), com guardas de memória de
  `512 MiB`.

## 3. Registro e build

1. Em `src/register_types.cpp`:
   - inclua `"noises/<algoritmo>/<algoritmo>_noise.hpp"`;
   - registre a classe com `GDREGISTER_CLASS(<Algoritmo>Noise);` dentro de
     `initialize_perlin_module`.
2. Em `CMakeLists.txt`:
   - adicione `"${CMAKE_CURRENT_SOURCE_DIR}/src/noises/<algoritmo>"` em
     `target_include_directories` (dentro de `perlin_apply_common_options`);
   - adicione `src/noises/<algoritmo>/<algoritmo>_noise.cpp` em
     `add_library(perlin_noise SHARED ...)`.

## 4. Convenções de código e API

- **Fronteira GDScript ↔ C++:** sempre use `int64_t` e `double` nas assinaturas
  expostas via `ClassDB::bind_method`.
- **Setters de novas propriedades:** devem expor `PROPERTY_HINT_RANGE` (ou
  `PROPERTY_HINT_ENUM` + `BIND_ENUM_CONSTANT`), emitir `WARN_PRINT` se a entrada
  for inválida, aplicar `std::clamp` e emitir `changed` **somente** se o valor
  armazenado mudou.
- **Enums espelhados:** se o núcleo STL tiver um `enum class`, espelhe-o na
  classe registrada e valide a igualdade dos valores com `static_assert` no
  `.cpp`.
- **Sem laços pesados em GDScript:** iterações por pixel, vértice ou voxel
  pertencem às APIs em lote em C++.
- **Idioma:** identificadores, nomes de arquivos e pastas em **inglês**;
  comentários, documentação e mensagens de commit em **português** (no
  imperativo, ex.: `adiciona suporte inicial a SimplexNoise`).

## 5. Checklist para Pull Request

Antes de abrir o PR, valide o núcleo sem precisar de `godot-cpp`:

```bash
cmake -B build-core -G Ninja -DPERLIN_BUILD_EXTENSION=OFF
cmake --build build-core
ctest --test-dir build-core --output-on-failure
```

Inclua ou verifique no PR:

- [ ] `<algoritmo>_core.hpp` compila sem `godot-cpp` e sem warnings relevantes.
- [ ] Testes de determinismo por semente (mesma semente → saída idêntica;
      sementes diferentes → saídas diferentes).
- [ ] Testes de continuidade nas fronteiras de célula (2D e 3D).
- [ ] Testes de estabilidade para coordenadas grandes (`|x| > INT_MAX`, ex.:
      `3.0e9`), garantindo valores finitos e dentro da faixa esperada.
- [ ] Medição empírica de faixa de valores (`min`, `max`, média, desvio padrão
      e ocupação de `[0, 255]`) com `seed = 42` e `400 000` amostras.
- [ ] Compilação da GDExtension verificada (ou aprovada pela CI em Windows e
      Linux).

## 6. Notas práticas para Simplex Noise

Ao integrar o Simplex Noise em `src/noises/simplex/`, documente explicitamente
no cabeçalho ou na descrição do PR:

1. **Variante adotada:** Simplex clássico (Perlin, 2001; Gustavson, 2005) ou
   OpenSimplex2 (como usado no `FastNoiseLite` da Godot 4), pois há diferenças
   nos fatores de inclinação (*skewing*), raios de atenuação (`0.5` vs. `0.6`) e
   conjuntos de gradientes.
2. **Fatores de escala (normalização):** explicite os multiplicadores aplicados
   para trazer a saída de 2D (ex.: `70.0` em Gustavson) e 3D (ex.: `32.0`) para
   o intervalo aproximado `[-1, 1]`.
3. **Faixa empírica medida:** registre o mínimo, máximo e desvio padrão reais em
   `tests/`, já que os fatores clássicos da literatura costumam ser aproximações
   e impactam diretamente a comparação com `PerlinNoise` sob a mesma
   `NoiseBase`.
4. **Licença/proveniência:** mencione a referência teórica seguida (e, se for o
   caso, evite algoritmos proprietários ou deixe clara a compatibilidade com a
   licença MIT deste repositório).
