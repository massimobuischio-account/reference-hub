# Come contribuire

## Aggiungere una voce

1. Individua la categoria (cartella) e il file tematico più adatto.
2. Aggiungi la voce **in ordine alfabetico** nella sezione giusta, con questo formato:

   ```markdown
   - [Nome risorsa](https://url) — Breve descrizione in una riga. `tag1` `tag2`
   ```

3. Usa sempre `https://` e l'URL canonico (senza parametri di tracciamento come `utm_*`).
4. Descrizione: una riga, in italiano, scritta con parole tue; spiega *a cosa serve*.
5. Tag: da 1 a 3, scelti dall'elenco sotto quando possibile.

## Tag standard

| Tag | Significato |
|-----|-------------|
| `gratuito` | Uso gratuito senza limitazioni significative |
| `freemium` | Piano gratuito con funzioni a pagamento |
| `a-pagamento` | Richiede abbonamento o licenza |
| `open-source` | Codice sorgente disponibile |
| `api` | Offre un'API programmatica |
| `ai` | Legato a intelligenza artificiale / machine learning |
| `dati` | Fornisce o elabora dataset |
| `design` | Pertinente a design e visual |
| `accademico` | Orientato alla ricerca accademica |

## Creare una nuova categoria o sottocategoria

- **Sottocategoria**: copia `_templates/sottocategoria.md` nella cartella della categoria, rinominalo in `kebab-case.md` e aggiungi il link nel `README.md` della categoria.
- **Categoria**: crea una cartella `NN-nome-categoria/` (numero progressivo a due cifre), copia `_templates/categoria-README.md` come `README.md` e aggiungi la riga nella tabella del `README.md` principale.

## Rimuovere o archiviare una voce

- Link morto senza alternative: rimuovi la voce e annotalo in `CHANGELOG.md`.
- Risorsa non più mantenuta ma ancora utile: spostala nella sezione `## Archiviate` del file, con la nota `(non più mantenuta)`.

## Convenzioni dei commit

```
add(categoria): nome risorsa
update(categoria): cosa cambia
remove(categoria): nome risorsa — motivo
docs: modifiche a README/CONTRIBUTING
```
