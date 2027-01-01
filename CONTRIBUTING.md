# Guia de contribuição

Este guia descreve como adicionar novos algoritmos de ruído ao
`godot-procedural-noise` (como Simplex Noise, Worley ou Value Noise) usando a
infraestrutura já pronta em `src/common/`.

## 1. Estrutura de diretórios

Crie uma subpasta em `snake_case` dentro de `src/noises/`:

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

O núcleo matemático deve ser um cabeçalho C++17 escrito apenas com a STL, sem
incluir nenhum arquivo de `godot-cpp`. Esse isolamento permite compilar e rodar
`tests/` e `benchmark/` em segundos, fora da engine. Sempre que o algoritmo
depender de tabela embaralhada por semente, reutilize
`common/permutation_table.hpp`.

Faça os cálculos internos de piso, parte fracionária, gradientes e interpolação
em `double`, evitando `static_cast<float>`. Ao converter coordenadas para
índices de tabela, use `std::floor` seguido de `int64_t` antes de aplicar
máscaras como `& 255` ou `& 511`; isso evita *Undefined Behavior* acima de
`INT_MAX`.

A interface mínima recomendada para o núcleo expõe:
- `set_seed(int64_t p_seed)`
- `int64_t get_seed() const`
- `double calculate_2d(double x, double y) const`
- `double calculate_3d(double x, double y, double z) const`

## 2. Contrato mínimo da `NoiseBase`

A subclasse `<Algoritmo>Noise` (por exemplo, `SimplexNoise`) herda de
`NoiseBase` como `final` e sobrescreve apenas quatro métodos:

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

A subclasse entrega somente uma oitava (`get_noise_2d` e `get_noise_3d`). Tudo o
mais vem da `NoiseBase`:

- propriedades `seed`, `octaves`, `persistence`, `lacunarity`,
  `weighted_strength` e `fractal_type`;
- emissão do sinal `changed` via idioma NVI (`set_seed` só chama `apply_seed`
  quando o valor muda);
- `randomize_seed()`;
- `get_fractal_noise_2d` e `get_fractal_noise_3d` (FBM, Ridged e Billow);
- as 6 APIs em lote paralelizadas com OpenMP (`get_fbm_image_data`,
  `get_fbm_volume_data`, `get_heightmap_data`, `get_terrain_mesh_arrays`,
  `get_solid_voxels` e `get_solid_voxel_transforms`), com teto de `512 MiB`.

## 3. Registro e build

1. Em `src/register_types.cpp`, inclua
   `"noises/<algoritmo>/<algoritmo>_noise.hpp"` e registre a classe com
   `GDREGISTER_CLASS(<Algoritmo>Noise);` dentro de `initialize_perlin_module`.
2. Em `CMakeLists.txt`, adicione
   `"${CMAKE_CURRENT_SOURCE_DIR}/src/noises/<algoritmo>"` em
   `target_include_directories` (dentro de `perlin_apply_common_options`) e
   inclua `src/noises/<algoritmo>/<algoritmo>_noise.cpp` em
   `add_library(perlin_noise SHARED ...)`.

## 4. Convenções de código e API

Na fronteira GDScript ↔ C++, exponha sempre `int64_t` e `double` via
`ClassDB::bind_method`. Setters de novas propriedades precisam declarar
`PROPERTY_HINT_RANGE` (ou `PROPERTY_HINT_ENUM` junto a `BIND_ENUM_CONSTANT`),
avisar com `WARN_PRINT` quando a entrada for inválida, aplicar `std::clamp` e
emitir `changed` apenas se o valor guardado mudar. Se o núcleo STL definir um
`enum class`, espelhe-o na classe registrada e confira os valores com
`static_assert` no `.cpp`.

Mantenha iterações sobre pixels, vértices ou voxels no lado C++ (nas APIs em
lote), nunca em GDScript. Identificadores, arquivos e pastas ficam em inglês;
comentários, documentação e commits seguem em português, com mensagens no
imperativo (por exemplo, `adiciona suporte inicial a SimplexNoise`).

A formatação e a análise estática do código C++ seguem os arquivos na raiz do
repositório:

- `.clang-format`: estilo C++17, base LLVM, 4 espaços de indentação, limite de
  100 colunas, `NamespaceIndentation: All`, `PointerAlignment: Left` e
  ordenação automática de includes. A CI verifica esse padrão em todo push e PR
  com `clang-format --dry-run --Werror`.
- `.clang-tidy`: verificações calibradas de `bugprone-*`, `performance-*` e
  modernizações pontuais (`nullptr`, `override`, `emplace`), filtrando
  `godot-cpp/`.
- `.editorconfig` e `.gitattributes`: padronização de fim de linha (`LF`),
  encoding UTF-8 e indentação para GDScript, shaders, CMake, YAML, JSON e
  Markdown (além de C/C++).

O `CMakeLists.txt` ativa `-Wall -Wextra` nos alvos do projeto (com `godot-cpp`
marcado como `SYSTEM` no CMake 3.25+ para evitar ruído do submódulo). Antes de
abrir um PR, formate os arquivos alterados com `clang-format -i` (ou deixe o
editor formatar automaticamente via `clangd`).

## 5. Checklist para pull request

Antes de abrir o PR, valide o núcleo sem precisar de `godot-cpp`:

```bash
cmake -B build-core -G Ninja -DPERLIN_BUILD_EXTENSION=OFF
cmake --build build-core
ctest --test-dir build-core --output-on-failure
```

Confirme os pontos abaixo:

- [ ] Código C++ formatado conforme o `.clang-format` da raiz (verificado na CI).
- [ ] Compilação limpa sob `-Wall -Wextra` e sem novos avisos relevantes do `.clang-tidy`.
- [ ] `<algoritmo>_core.hpp` compila sem `godot-cpp` e sem avisos relevantes.
- [ ] Testes de determinismo (mesma semente gera saída idêntica; sementes
      diferentes geram saídas distintas).
- [ ] Testes de continuidade nas fronteiras de célula (2D e 3D).
- [ ] Testes com coordenadas grandes (`|x| > INT_MAX`, ex.: `3.0e9`), garantindo
      valores finitos e dentro da faixa esperada.
- [ ] Faixa empírica medida (`min`, `max`, média, desvio padrão e ocupação de
      `[0, 255]`) com `seed = 42` e `400 000` amostras.
- [ ] Build da GDExtension confirmado (localmente ou na CI em Windows e Linux).

## 6. Notas práticas para Simplex Noise

Se estiver integrando o Simplex Noise em `src/noises/simplex/`, deixe claros no
cabeçalho ou na descrição do PR a variante escolhida e os fatores de escala.
O Simplex clássico (Perlin, 2001; Gustavson, 2005) e o OpenSimplex2 (usado no
`FastNoiseLite` da Godot 4) diferem nos fatores de inclinação (*skewing*), nos
raios de atenuação (`0.5` vs. `0.6`) e nos conjuntos de gradientes.

Registre também os multiplicadores usados para normalizar a saída em 2D (como
`70.0` em Gustavson) e 3D (como `32.0`) para perto de `[-1, 1]`, junto com o
mínimo, o máximo e o desvio padrão realmente medidos em `tests/`. Como esses
fatores da literatura costumam ser aproximações, os números reais são
essenciais ao comparar `SimplexNoise` e `PerlinNoise` sob a mesma `NoiseBase`.
Por fim, cite a referência teórica seguida e confirme a compatibilidade com a
licença MIT do repositório.
