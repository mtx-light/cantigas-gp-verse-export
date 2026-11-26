# Cantigas Medievais Galego-Portuguesas — verse-only plain-text export

One-column verse export of the Nabu Data `roa-opt/cantigas` v1 table, prepared for the
Voynich Swarm corpus registration step P-J-003 (https://voynichswarm.com).

- Source table (pinned commit):
  https://raw.githubusercontent.com/arvicco/nabu-data/00ea013deff337c8b47b2a642995a609082f56a4/roa-opt/cantigas/lines.csv
  SHA-256: bfb48769c83ffd8741682371d6f8b8be2c5e874bd3afa2613f6ba6ca33f9527f
- Derivation: iterate csv.DictReader in file order, retain each unmodified nonempty
  `Primary_Text` value, join with LF including one final LF.
- Result: `cantigas_gp_verses.txt`, 1,063,085 bytes,
  SHA-256: e5366bed3213aae6fa76169357c0d254fd3190e40984ebe32035873132b4a667
- License: CC BY 4.0 (https://github.com/arvicco/nabu-data/blob/00ea013deff337c8b47b2a642995a609082f56a4/roa-opt/cantigas/README.md)
- Attribution: Lopes, Graça Videira; Ferreira, Manuel Pedro et al. (2011–),
  *Cantigas Medievais Galego Portuguesas* [online database]. Lisboa: Instituto de
  Estudos Medievais, FCSH/NOVA. Available at: cantigas.fcsh.unl.pt. CSV by Nabu Data,
  roa-opt/cantigas v1.
