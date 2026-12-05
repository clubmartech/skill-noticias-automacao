# Imagem de destaque da notícia

- Uma imagem por notícia, na proporção e dimensão padrão do site (`marca.json` e o tema do CMS dizem; 3:2 e 1536×1024 são um
  padrão comum), **sem texto visível**. Com a skill `imagens-de-destaque`, gere em lote e em sequência. Em runtime com ferramenta de
  imagem própria, use o template abaixo, substituindo os colchetes.

> Create a premium editorial image, ultra-realistic and high-definition, with sophisticated advertising-quality execution. The image should clearly communicate [TEMA PRINCIPAL AQUI], conveying [EMOÇÃO / CLIMA AQUI].
> The composition should follow a modern visual language suited to [SEGMENTO DO PROJETO], with a realistic, physical look, using concrete, detailed objects instead of paper collage. The main focus should be [OBJETO CONCRETO DO SUJEITO, ex.: um badge 3D da marca, um cofre digital, um dispositivo premium, um instrumento do ofício], positioned as the dominant visual anchor of the scene.
> If a brand, platform, or company is involved, include the official logo prominently, represented as a realistic physical element, for example on a block, plaque, display, card, screen, badge, packaging element, device, or high-end 3D object. The logo must remain accurate, recognizable, clean, and undistorted.
> The scene should contain a large number of meaningful visual components, clearly organized, with 6 to 12 secondary elements related to the article topic, such as: [6 A 12 OBJETOS CONCRETOS]. These elements should feel like real objects in a premium studio setup, not flat illustrations. The composition should be rich but controlled, featuring one very clear primary focal point; two or three strong secondary focal points; visual depth; strong hierarchy; natural overlap between objects; a balance between density and readability.
> Use a frontal editorial angle, 3/4 angle, close-up, or slightly top-down composition, depending on what best highlights the main element.
> Lighting should be soft studio lighting, with subtle shadows, crisp materials, and realistic texture. The final result should feel like a mix of high-end product photography, editorial art direction, and premium realistic 3D design.

- **Cores dominantes:** as da paleta do projeto (`marca.json`: `cores.primaria`, `cores.secundaria`, `cores.fundo`); acrescente ao
  prompt "dominant colors: [HEX/nomes]". Sem `marca.json`, use paleta neutra.
- **Metáfora concreta do fato**, nunca ilustração genérica do tema (nunca o "cérebro azul" para IA, nunca o "aperto de mão" para parceria).
- Logo oficial só de fonte oficial; não redesenhe a marca de terceiros.
- Regras completas, etapas de upload e conversão para formato leve (WebP/AVIF) na skill `imagens-de-destaque`.
