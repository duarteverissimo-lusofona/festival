# Festival — NOS Alive'26

## O que fiz

A aplicação Django do festival NOS Alive'26 incompleta e com vários erros. O meu trabalho foi analisar cada parte — modelos, URLs, views e templates — encontrar o que estava mal e corrigir tudo para que ficasse funcional. Abaixo descrevo o que encontrei e o que corrigi.

### Modelos (`models.py`)

Comecei pelo `models.py`, que já estava dado como correto. Confirmei que define quatro modelos:

- **Banda** — tem um nome.
- **Palco** — tem um nome.
- **Dia** — tem uma data.
- **Concerto** — liga uma banda a um dia, uma hora e um palco, usando `ForeignKey` com `related_name="concertos"`.

Não alterei nada aqui porque já estava tudo bem.

### URLs (`urls.py`)

No `project/urls.py` estava tudo correto — inclui o admin e redireciona o tráfego para `festival.urls`.

Já no `festival/urls.py` encontrei dois problemas:

- **Faltava a rota para os dias.** O menu no layout tinha um link `{% url 'dias' %}`, mas não existia nenhuma rota com esse nome. Adicionei `path('dias/', views.dias_view, name='dias')`.
- **A view `palcos_view` era referenciada na rota `palcos/`, mas essa função não existia nas views.** O URL apontava para algo que não existia. Mantive a rota e criei a view correspondente (descrito abaixo).

### Views (`views.py`)

Foi aqui que encontrei os problemas mais graves:

- **Faltavam imports.** Só era importado `Palco`, mas as views usavam `Dia` e `Concerto`. Adicionei os imports de `Dia`, `Concerto` e `Banda`, e também adicionei `get_object_or_404` do `django.shortcuts`.
- **A `palcos_view` não existia.** O URL `palcos/` apontava para `views.palcos_view`, mas essa função simplesmente não estava definida. Criei-a — vai buscar todos os palcos com `Palco.objects.all()` e passa-os ao template.
- **A `dias_view` usava `Dia` sem o importar.** A função existia e a lógica estava correta, mas como `Dia` não estava nos imports, ia dar erro. Corrigi ao adicionar o import.
- **A `concerto_view` estava incompleta.** A linha do queryset estava literalmente `concerto = ` — sem nada à frente, o que é um erro de sintaxe. Completei com `concerto = get_object_or_404(Concerto, pk=id)` para ir buscar o concerto pelo ID e devolver 404 se não existir.

### Templates

Verifiquei todos os templates em `festival/templates/festival/`:

- **`layout.html`** — o template base estava correto. O menu tinha links para Início, Dias e Palcos usando `{% url %}`. Só funcionava depois de eu ter adicionado a rota `dias` no `urls.py`.
- **`index.html`** — a página inicial estava correta, sem alterações necessárias.
- **`dias.html` não existia.** A view `dias_view` renderizava `festival/dias.html`, mas esse template não existia. Criei-o seguindo o mesmo padrão do `palcos.html` — lista cada dia e, para cada dia, mostra os concertos como cartões clicáveis que levam à página de detalhe do concerto.
- **`palcos.html` tinha links vazios.** Os concertos apareciam como cartões, mas o `<a href="">` estava vazio — ao clicar, não ia a lado nenhum. Corrigi para `<a href="{% url 'concerto' concerto.id %}">` para que cada concerto leve à sua página de detalhe.
- **`concerto.html` não mostrava a hora.** O template mostrava a banda, o dia e o palco, mas faltava a hora do concerto. Adicionei `<p><strong>Hora:</strong> {{ concerto.hora }}</p>`.

### Resumo das correções

| Ficheiro | Problema | Correção |
|---|---|---|
| `festival/urls.py` | Faltava a rota `dias/` | Adicionei `path('dias/', views.dias_view, name='dias')` |
| `festival/views.py` | Faltavam imports de `Dia`, `Concerto`, `Banda` e `get_object_or_404` | Adicionei todos os imports necessários |
| `festival/views.py` | `palcos_view` não existia | Criei a função com `Palco.objects.all()` |
| `festival/views.py` | `concerto_view` tinha queryset incompleto (`concerto = `) | Completei com `get_object_or_404(Concerto, pk=id)` |
| `templates/festival/dias.html` | Template não existia | Criei o template com listagem de dias e concertos |
| `templates/festival/palcos.html` | Links dos concertos estavam vazios (`href=""`) | Corrigi para `{% url 'concerto' concerto.id %}` |
| `templates/festival/concerto.html` | Faltava o campo hora | Adicionei `{{ concerto.hora }}` |

### Conclusão

Depois de todas estas correções, a aplicação ficou totalmente funcional. Todos os links do menu funcionam, todas as views devolvem os dados corretos, todos os templates existem e os links dentro deles apontam para as páginas certas. Corri `python manage.py check` e não foram identificados problemas.