function escaparHTML(texto) {
  const div = document.createElement("div");
  div.textContent = texto || "";
  return div.innerHTML;
}

const toastEl = document.getElementById("toast");
function mostrarToast(mensagem) {
  toastEl.textContent = mensagem;
  toastEl.classList.add("visivel");
  setTimeout(() => {
    toastEl.classList.remove("visivel");
  }, 3000);
}

// 1. MENU MOBILE
const btnMenu = document.getElementById("btn-menu");
const menuNav = document.getElementById("menu-nav");

btnMenu.addEventListener("click", () => {
  const aberto = menuNav.classList.toggle("aberto");
  btnMenu.setAttribute("aria-expanded", String(aberto));
});

menuNav.querySelectorAll("a").forEach((link) => {
  link.addEventListener("click", () => {
    menuNav.classList.remove("aberto");
    btnMenu.setAttribute("aria-expanded", "false");
  });
});

// 2. BOTÃO VOLTAR AO TOPO
const btnTopo = document.getElementById("btn-topo");
window.addEventListener("scroll", () => {
  if (window.scrollY > 360) {
    btnTopo.classList.add("visivel");
  } else {
    btnTopo.classList.remove("visivel");
  }
});

btnTopo.addEventListener("click", () => {
  window.scrollTo({ top: 0, behavior: "smooth" });
});

// 3. MODAL DE LEITURA (NOTÍCIAS E BIBLIOTECA)
const modalGeral = document.getElementById("modal-geral");
const fecharModalBtn = document.getElementById("fechar-modal");
const modalTag = document.getElementById("modal-tag");
const modalTitulo = document.getElementById("modal-titulo");
const modalMeta = document.getElementById("modal-meta");
const modalCorpo = document.getElementById("modal-corpo");
const modalLinkWrapper = document.getElementById("modal-link-wrapper");
const modalLink = document.getElementById("modal-link");

function abrirModal({ tag, titulo, meta, corpo, link }) {
  modalTag.textContent = tag;
  modalTitulo.textContent = titulo;
  modalMeta.textContent = meta;
  modalCorpo.textContent = corpo;

  if (link) {
    modalLink.href = link;
    modalLinkWrapper.style.display = "block";
  } else {
    modalLinkWrapper.style.display = "none";
  }

  modalGeral.classList.add("aberto");
  modalGeral.setAttribute("aria-hidden", "false");
}

function fecharModal() {
  modalGeral.classList.remove("aberto");
  modalGeral.setAttribute("aria-hidden", "true");
}

fecharModalBtn.addEventListener("click", fecharModal);
modalGeral.addEventListener("click", (e) => {
  if (e.target === modalGeral) fecharModal();
});
document.addEventListener("keydown", (e) => {
  if (e.key === "Escape") fecharModal();
});

// 4. HORÁRIO DAS AULAS
const HORARIOS_TURMAS = {
  "1ano": {
    titulo: "1º Ano — Ensino Médio + Técnico em Desenvolvimento de Sistemas",
    linhas: [
      ["07h30 - 08h20", "Português", "Matemática", "Lógica de Prog.", "História", "Inglês"],
      ["08h20 - 09h10", "Português", "Matemática", "Lógica de Prog.", "Geografia", "Biologia"],
      ["09h10 - 09h30", "Intervalo", "Intervalo", "Intervalo", "Intervalo", "Intervalo"],
      ["09h30 - 10h20", "Física", "Química", "HTML e CSS", "Biologia", "Matemática"],
      ["10h20 - 11h10", "Artes", "Sociologia", "HTML e CSS", "Filosofia", "Ed. Física"],
      ["11h10 - 13h00", "Almoço / Descanso", "Almoço / Descanso", "Almoço / Descanso", "Almoço / Descanso", "Almoço / Descanso"],
      ["13h00 - 14h40", "Sistemas Operac.", "Redação", "Projeto de Vida", "Banco de Dados", "Eletiva"],
      ["14h40 - 16h20", "Informática Básica", "Estudo Orientado", "Prática de Lab.", "Estudo Orientado", "Clube Juvenil"]
    ]
  },
  "2ano": {
    titulo: "2º Ano — Ensino Médio + Técnico em Desenvolvimento de Sistemas",
    linhas: [
      ["07h30 - 08h20", "Matemática", "Português", "JavaScript", "Física", "Química"],
      ["08h20 - 09h10", "Matemática", "Redação", "JavaScript", "História", "Geografia"],
      ["09h10 - 09h30", "Intervalo", "Intervalo", "Intervalo", "Intervalo", "Intervalo"],
      ["09h30 - 10h20", "Banco de Dados", "Biologia", "Desenv. Web", "Inglês", "Português"],
      ["10h20 - 11h10", "Banco de Dados", "Filosofia", "Desenv. Web", "Sociologia", "Ed. Física"],
      ["11h10 - 13h00", "Almoço / Descanso", "Almoço / Descanso", "Almoço / Descanso", "Almoço / Descanso", "Almoço / Descanso"],
      ["13h00 - 14h40", "Eng. de Software", "Prática de Lab.", "Projeto Integrador", "Matemática ENEM", "Eletiva"],
      ["14h40 - 16h20", "Estudo Orientado", "Projeto Integrador", "Redes de Comp.", "Redação ENEM", "Clube Juvenil"]
    ]
  },
  "3ano": {
    titulo: "3º Ano — Ensino Médio + Técnico em Desenvolvimento de Sistemas",
    linhas: [
      ["07h30 - 08h20", "Português / ENEM", "Matemática / ENEM", "Projeto Integrador", "Química", "Física"],
      ["08h20 - 09h10", "Redação Nota 1000", "Matemática / ENEM", "Projeto Integrador", "Biologia", "História"],
      ["09h10 - 09h30", "Intervalo", "Intervalo", "Intervalo", "Intervalo", "Intervalo"],
      ["09h30 - 10h20", "Programação Web", "Geografia", "APIs e Nuvem", "Inglês", "Sociologia"],
      ["10h20 - 11h10", "Programação Web", "Filosofia", "GitHub e Deploy", "Ed. Física", "Revisão ENEM"],
      ["11h10 - 13h00", "Almoço / Descanso", "Almoço / Descanso", "Almoço / Descanso", "Almoço / Descanso", "Almoço / Descanso"],
      ["13h00 - 14h40", "Lab. Sistemas", "Simulado ENEM", "Orientação TCC/PI", "Estudo Orientado", "Eletiva"],
      ["14h40 - 16h20", "Desenv. Mobile", "Prática Profissional", "Orientação TCC/PI", "Redação", "Tutoria"]
    ]
  }
};

const botoesTurma = document.querySelectorAll(".btn-turma");
const tituloTurmaEl = document.getElementById("titulo-turma");
const corpoHorariosEl = document.getElementById("corpo-horarios");

function renderizarHorarios(chaveTurma) {
  const dados = HORARIOS_TURMAS[chaveTurma];
  if (!dados) return;

  tituloTurmaEl.textContent = dados.titulo;
  corpoHorariosEl.innerHTML = dados.linhas
    .map((linha) => {
      const ehIntervalo = linha[1] === "Intervalo" || linha[1].includes("Almoço");
      return `
        <tr class="${ehIntervalo ? "linha-intervalo" : ""}">
          ${linha.map((celula) => `<td>${escaparHTML(celula)}</td>`).join("")}
        </tr>
      `;
    })
    .join("");
}

botoesTurma.forEach((btn) => {
  btn.addEventListener("click", () => {
    botoesTurma.forEach((b) => b.classList.remove("ativo"));
    btn.classList.add("ativo");
    renderizarHorarios(btn.dataset.turma);
  });
});

// 5. NOTÍCIAS ESCOLARES
const NOTICIAS = [
  {
    id: 1,
    categoria: "Curso Técnico",
    data: "09/12/2026",
    titulo: "Apresentação do Projeto Integrador em Desenvolvimento de Sistemas",
    resumo: "Estudantes do Ensino Médio Técnico apresentam sites e soluções digitais desenvolvidos com IA, GitHub e Vercel.",
    conteudo:
      "Os estudantes do Curso Técnico em Desenvolvimento de Sistemas do CETI Verônica Celestina Dias apresentam nesta semana seus Projetos Integradores.\n\nSob orientação do professor Djalma, os projetos unem criatividade, resolução de problemas reais da comunidade escolar e publicação profissional na nuvem usando Google AI Studio, GitHub e Vercel."
  },
  {
    id: 2,
    categoria: "Eventos",
    data: "04/12/2026",
    titulo: "Semana de Conscientização e Combate ao Bullying na Escola",
    resumo: "Palestras, rodas de conversa e lançamento do Canal Seguro online reforçam a cultura de paz entre os alunos.",
    conteudo:
      "Com o tema 'Respeito é o Nosso Código', toda a comunidade do CETI Verônica Celestina Dias participou de atividades educativas sobre empatia, convivência saudável e prevenção ao cyberbullying.\n\nAgora, qualquer estudante também pode utilizar o Canal Seguro disponível aqui no site para pedir orientação ou relatar situações de forma anônima."
  },
  {
    id: 3,
    categoria: "Avisos",
    data: "01/12/2026",
    titulo: "Biblioteca Digital ganha novos materiais gratuitos para o ENEM",
    resumo: "Acervo online recebe apostilas de redação, literatura brasileira e matemática básica para acesso pelo celular.",
    conteudo:
      "A Biblioteca Digital escolar foi atualizada com novos guias de estudo para o ENEM e obras clássicas da literatura brasileira em domínio público.\n\nOs materiais podem ser consultados a qualquer hora pelo computador ou smartphone diretamente na seção Biblioteca Digital deste portal."
  },
  {
    id: 4,
    categoria: "Eventos",
    data: "25/11/2026",
    titulo: "Jogos Interclasses e Mostra Cultural movimentam Campo Alegre do Fidalgo",
    resumo: "Torneios esportivos, apresentações artísticas e trabalhos científicos integraram turmas dos três anos.",
    conteudo:
      "A quadra e o pátio da escola receberam estudantes, professores e famílias em um dia especial de esporte, arte e conhecimento científico.\n\nO evento fortaleceu o espírito de equipe e o protagonismo juvenil dos alunos da Unidade Escolar Verônica Celestina Dias."
  }
];

const gridNoticias = document.getElementById("grid-noticias");
const botoesFiltroNoticia = document.querySelectorAll(".btn-filtro");
let categoriaNoticiaAtual = "Todas";

function renderizarNoticias() {
  const filtradas = NOTICIAS.filter(
    (n) => categoriaNoticiaAtual === "Todas" || n.categoria === categoriaNoticiaAtual
  );

  gridNoticias.innerHTML = filtradas
    .map(
      (n) => `
      <article class="card-noticia">
        <div>
          <div class="noticia-meta">
            <span class="noticia-cat">${escaparHTML(n.categoria)}</span>
            <span>${escaparHTML(n.data)}</span>
          </div>
          <h3>${escaparHTML(n.titulo)}</h3>
          <p>${escaparHTML(n.resumo)}</p>
        </div>
        <button class="btn-noticia" type="button" onclick="abrirNoticia(${n.id})">
          Ler notícia completa →
        </button>
      </article>
    `
    )
    .join("");
}

window.abrirNoticia = function (id) {
  const noticia = NOTICIAS.find((n) => n.id === id);
  if (!noticia) return;
  abrirModal({
    tag: noticia.categoria,
    titulo: noticia.titulo,
    meta: `Publicado em ${noticia.data} • CETI Verônica Celestina Dias`,
    corpo: noticia.conteudo,
    link: null
  });
};

botoesFiltroNoticia.forEach((btn) => {
  btn.addEventListener("click", () => {
    botoesFiltroNoticia.forEach((b) => b.classList.remove("ativo"));
    btn.classList.add("ativo");
    categoriaNoticiaAtual = btn.dataset.categoria;
    renderizarNoticias();
  });
});

// 6. BIBLIOTECA DIGITAL
const LIVROS = [
  {
    id: 1,
    titulo: "Introdução ao Desenvolvimento Web (HTML, CSS e JS)",
    autor: "MDN Web Docs / Apoio DS",
    categoria: "Desenvolvimento de Sistemas",
    descricao: "Guia completo para aprender estruturação HTML5, design responsivo com CSS3 e interatividade em JavaScript.",
    resumo: "Material indicado para estudantes do Ensino Médio Técnico em Desenvolvimento de Sistemas. Explica desde a criação da primeira página HTML até Flexbox, Grid Layout, manipulação do DOM e boas práticas de publicação web.",
    link: "https://developer.mozilla.org/pt-BR/docs/Learn"
  },
  {
    id: 2,
    titulo: "Lógica de Programação e Algoritmos",
    autor: "Guia Aberto de Programação",
    categoria: "Desenvolvimento de Sistemas",
    descricao: "Variáveis, estruturas condicionais, laços de repetição, vetores e funções explicados passo a passo.",
    resumo: "Conteúdo fundamental para desenvolver o pensamento computacional e construir aplicações web organizadas em JavaScript e outras linguagens.",
    link: "https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Guide"
  },
  {
    id: 3,
    titulo: "Dom Casmurro",
    autor: "Machado de Assis",
    categoria: "Literatura Brasileira",
    descricao: "Um dos maiores clássicos da literatura nacional, obra em domínio público essencial para o ENEM.",
    resumo: "Narrado por Bento Santiago, o romance retrata sua juventude, o amor por Capitu e os conflitos psicológicos que atravessam a obra. Leitura indispensável para compreender o Realismo no Brasil.",
    link: "http://www.dominiopublico.gov.br/pesquisa/DetalheObraForm.do?select_action=&co_obra=2077"
  },
  {
    id: 4,
    titulo: "Memórias Póstumas de Brás Cubas",
    autor: "Machado de Assis",
    categoria: "Literatura Brasileira",
    descricao: "Obra inovadora e irônica que marca o início do Realismo na literatura brasileira.",
    resumo: "Escrito sob a perspectiva de um 'defunto autor', o livro faz uma crítica bem-humorada e profunda à sociedade brasileira do século XIX. Disponível gratuitamente em domínio público.",
    link: "http://www.dominiopublico.gov.br/pesquisa/DetalheObraForm.do?select_action=&co_obra=2087"
  },
  {
    id: 5,
    titulo: "O Cortiço",
    autor: "Aluísio Azevedo",
    categoria: "Literatura Brasileira",
    descricao: "Romance naturalista que retrata a vida coletiva e as desigualdades sociais no Brasil.",
    resumo: "Obra de grande valor histórico e literário frequentemente cobrada em vestibulares e usada como repertório sociocultural em redações.",
    link: "http://www.dominiopublico.gov.br/pesquisa/DetalheObraForm.do?select_action=&co_obra=1837"
  },
  {
    id: 6,
    titulo: "Cartilha do Participante — Redação ENEM",
    autor: "INEP / Ministério da Educação",
    categoria: "ENEM e Redação",
    descricao: "Manual oficial com as 5 competências da redação do ENEM e exemplos de textos nota 1000.",
    resumo: "Guia essencial para entender exatamente como a banca avalia a tese, a argumentação, a coesão textual e a proposta de intervenção respeitando os direitos humanos.",
    link: "https://www.gov.br/inep/pt-br/areas-de-atuacao/avaliacao-e-exames-educacionais/enem"
  },
  {
    id: 7,
    titulo: "Apostilas de Matemática — Portal da OBMEP",
    autor: "IMPA / OBMEP",
    categoria: "Matemática e Ciências",
    descricao: "Material gratuito com teoria e exercícios resolvidos de funções, geometria, probabilidade e lógica.",
    resumo: "Coleção completa de apostilas e videoaulas gratuitas voltadas para estudantes do Ensino Médio que desejam reforçar a base matemática e se preparar para olimpíadas e ENEM.",
    link: "https://portaldaobmep.impa.br/"
  },
  {
    id: 8,
    titulo: "Acervo Educacional Aberto eduCAPES",
    autor: "CAPES / MEC",
    categoria: "Matemática e Ciências",
    descricao: "Repositório público com livros digitais de Biologia, Física, Química, História e Geografia.",
    resumo: "Plataforma oficial com milhares de objetos educacionais gratuitos para pesquisa escolar, trabalhos interdisciplinares e preparação para provas.",
    link: "https://educapes.capes.gov.br/"
  }
];

const gridLivros = document.getElementById("grid-livros");
const buscaLivro = document.getElementById("busca-livro");
const filtroLivro = document.getElementById("filtro-livro");
const contadorLivros = document.getElementById("contador-livros");

function renderizarLivros() {
  const termo = buscaLivro.value.trim().toLowerCase();
  const categoria = filtroLivro.value;

  const filtrados = LIVROS.filter((livro) => {
    const bateBusca =
      livro.titulo.toLowerCase().includes(termo) ||
      livro.autor.toLowerCase().includes(termo) ||
      livro.descricao.toLowerCase().includes(termo);
    const bateCat = categoria === "Todos" || livro.categoria === categoria;
    return bateBusca && bateCat;
  });

  contadorLivros.textContent = `Exibindo ${filtrados.length} de ${LIVROS.length} materiais disponíveis.`;

  if (filtrados.length === 0) {
    gridLivros.innerHTML = `<p>Nenhum material encontrado com os filtros selecionados.</p>`;
    return;
  }

  gridLivros.innerHTML = filtrados
    .map(
      (livro) => `
      <article class="card-livro">
        <div>
          <span class="tag-livro">${escaparHTML(livro.categoria)}</span>
          <h3>${escaparHTML(livro.titulo)}</h3>
          <p class="autor-livro">${escaparHTML(livro.autor)}</p>
          <p class="desc-livro">${escaparHTML(livro.descricao)}</p>
        </div>
        <button class="btn btn-primario" type="button" onclick="abrirLivro(${livro.id})">
          📖 Ver Detalhes / Acessar
        </button>
      </article>
    `
    )
    .join("");
}

window.abrirLivro = function (id) {
  const livro = LIVROS.find((l) => l.id === id);
  if (!livro) return;
  abrirModal({
    tag: livro.categoria,
    titulo: livro.titulo,
    meta: `Autor / Fonte: ${livro.autor}`,
    corpo: livro.resumo,
    link: livro.link
  });
};

buscaLivro.addEventListener("input", renderizarLivros);
filtroLivro.addEventListener("change", renderizarLivros);

// 7. CANAL SEGURO DE COMBATE AO BULLYING
const checkboxAnonimo = document.getElementById("anonimo");
const campoNomeRelato = document.getElementById("campo-nome-relato");
const formBullying = document.getElementById("form-bullying");
const respostaProtocolo = document.getElementById("resposta-protocolo");

checkboxAnonimo.addEventListener("change", () => {
  campoNomeRelato.style.display = checkboxAnonimo.checked ? "none" : "block";
});

formBullying.addEventListener("submit", (e) => {
  e.preventDefault();
  const protocolo = "CETI-" + Math.floor(100000 + Math.random() * 900000);

  const novoRelato = {
    protocolo,
    anonimo: checkboxAnonimo.checked,
    nome: checkboxAnonimo.checked ? "Anônimo" : (document.getElementById("nome-aluno").value.trim() || "Não informado"),
    tipo: document.getElementById("tipo-bullying").value,
    local: document.getElementById("local-ocorrencia").value.trim(),
    relato: document.getElementById("relato").value.trim(),
    data: new Date().toLocaleString("pt-BR")
  };

  const salvos = JSON.parse(localStorage.getItem("ceti_relatos_bullying_v1") || "[]");
  salvos.unshift(novoRelato);
  localStorage.setItem("ceti_relatos_bullying_v1", JSON.stringify(salvos));

  respostaProtocolo.style.display = "block";
  respostaProtocolo.innerHTML = `
    <strong>✅ Relato registrado com segurança!</strong><br />
    Protocolo: <strong>${escaparHTML(protocolo)}</strong><br />
    A equipe escolar agradece sua confiança. Você não está sozinho(a).
  `;

  formBullying.reset();
  checkboxAnonimo.checked = true;
  campoNomeRelato.style.display = "none";
  mostrarToast("Relato seguro registrado!");
});

// 8. FORMULÁRIO DE CONTATO
const formContato = document.getElementById("form-contato");
const respostaContato = document.getElementById("resposta-contato");

formContato.addEventListener("submit", (e) => {
  e.preventDefault();
  const nome = document.getElementById("contato-nome").value.trim();
  const assunto = document.getElementById("contato-assunto").value;

  const mensagens = JSON.parse(localStorage.getItem("ceti_mensagens_contato_v1") || "[]");
  mensagens.unshift({
    nome,
    contato: document.getElementById("contato-email").value.trim(),
    assunto,
    mensagem: document.getElementById("contato-mensagem").value.trim(),
    data: new Date().toLocaleString("pt-BR")
  });
  localStorage.setItem("ceti_mensagens_contato_v1", JSON.stringify(mensagens));

  respostaContato.style.display = "block";
  respostaContato.innerHTML = `
    <strong>📩 Mensagem enviada com sucesso, ${escaparHTML(nome)}!</strong><br />
    Assunto: <em>${escaparHTML(assunto)}</em>. Nossa secretaria responderá em breve.
  `;

  formContato.reset();
  mostrarToast("Mensagem enviada para a escola!");
});

// INICIALIZAÇÃO
renderizarHorarios("1ano");
renderizarNoticias();
renderizarLivros();
