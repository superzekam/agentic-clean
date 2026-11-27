# agentic-repo-lint

Kodlama ajanlarının çalıştığı depolar için bir temizlik denetimi. Ajanların aylarca çalışmasının ardından depoda kimsenin fark etmediği şeyler birikir: hiç çağrılmayan beceriler, hiç kullanılmayan MCP sunucuları, artık var olmayan araçlara ilişkin talimatlar, iki dosyada tutulan aynı kurallar, tamamlanmış işlerden kalma ve ajanların hâlâ güncelmiş gibi okuduğu planlar. Bu beceri, ajanınızın bunları bulup bir rapor hazırlamasını sağlar.

Bu bir güvenlik tarayıcısı değildir ve herhangi bir düzeni zorunlu kılmaz. Her bulgu, ne olduğunu, size neye mal olduğunu ve bu konuda neler yapabileceğinizi açıklar. Karar sizin.

## Bir linter değil, bir prosedür

Bu beceri, ajanınızın izlediği bir prosedürdür. Dağınıklığın nerede biriktiğini, orada nasıl göründüğünü ve neden önemli olduğunu açıklar. Birlikte sunulan bir betik yoktur: ajan işletim sisteminizi ve kullandığınız ajanları öğrenir, bir şey belirsiz olduğunda güncel belgeleri kontrol eder ve makineniz için tek kullanımlık bir betik yazmaya değip değmeyeceğine kendisi karar verir.

## Bir çalıştırma nasıl ilerler?

1. **Durumu anlama:** Bu makinedeki işletim sistemi, kullanılan ajanlar ve her birinin talimatları, becerileri, MCP sunucularını, ayarları, kancaları, belleği ve günlükleri nerede tuttuğu belirlenir.
2. **Envanter:** Bu depoda başlatılan bir ajana ulaşan her şey, devraldığı genel yapılandırma da dâhil olmak üzere, ve her öğenin bağlam maliyeti çıkarılır.
3. **Kullanım kanıtı:** Yerel oturum günlüklerinizden her beceriyi ve MCP sunucusunu kaç oturumun kullandığı ve en son ne zaman kullanıldığı belirlenir.
4. **Değerlendirme:** Her öğenin arkasındaki dosya açıldıktan sonra hangi öğelerin gereksiz yük olduğuna karar verilir.
5. **Doğrulama:** Bir alt ajan, iddiaları olduğu gibi alır ve çürütmeye çalışır. Çürüttüğü bulgular kaldırılır.
6. **Raporlama:** En ağır bulgular önce gelecek şekilde numaralandırılmış bir rapor hazırlanır; her bulgunun yalnızca bu depoyu mu yoksa tüm depoları mı etkilediği belirtilir.

Çalıştırma sırasında hiçbir şey değiştirilmez. Daha sonra bazı bulguların uygulanmasını isterseniz ajan yalnızca bunları, yedeklerini alarak uygular.

## Neleri bulur?

Altı tür gereksiz yük:

| Tür | Örnek |
|---|---|
| **kullanılmayan** | 14 becerisi her oturumda listelenen ancak hiç çağrılmamış bir eklenti |
| **yanlış yerde** | Hiçbir ajanın yüklemediği bir klasördeki `SKILL.md`; ajanlarınızdan yalnızca birinin görebildiği bir beceri |
| **güncelliğini yitirmiş** | Artık kullanmadığınız bir araçla ilgili talimat satırları; artık bulunmayan bir MCP sunucusuna ait izin kuralları; tamamlanmış işlerden kalma plan klasörleri |
| **yinelenen** | İçerikleri farklı olan `AGENTS.md` ve `CLAUDE.md`; dört dosyada yapılandırılmış tek bir MCP sunucusu |
| **işlevsiz** | Betiği artık bulunmayan bir kanca; `AGENTS.md` içinde artık var olmayan bir yol |
| **ağır** | Bu deponun her oturumuna yüklenen, başka bir teknoloji yığınına ait bir beceri |

Kapsadığı alanlar: talimat dosyaları, bellek, beceriler, MCP sunucuları, ayarlar ve izin kuralları, kancalar, alt ajanlar ve komutlar, eklentiler ve ajanların deponun içinde bıraktıkları. Her öğenin arkasındaki gerekçeyle birlikte tam liste [`references/where-to-look.md`](skills/agentic-repo-lint/references/where-to-look.md) dosyasındadır.

## Desteklenen ajanlar

Başvuru belgesi, **Claude Code**, **Codex** ve **Antigravity** için başlangıç noktaları içerir. Beceri desteği olan diğer ajanlar için de prosedür geçerlidir: ajan, belgelerinde ilgili araçların karşılıklarını arar ve raporda neleri kapsayamadığını belirtir.

Kullanım sayıları, ajanın okuyabildiği oturum günlüklerine bağlıdır. Günlük yoksa rapor sıfır yerine “kanıt yok” der.

## Kurulum

```bash
npx skills add ozkayas/agentic-repo-lint -g
```

`main` dalını izlemek yerine belirli bir sürüme sabitlemek için [sürümler sayfasındaki](https://github.com/ozkayas/agentic-repo-lint/releases) etiketi ekleyin:

```bash
npx skills add ozkayas/agentic-repo-lint@<tag> -g
```

Ardından bir deponun içindeyken ajanınızdan çalıştırmasını isteyin. Claude Code'da:

```
/agentic-repo-lint
```

Yalnızca kullanıcı tarafından çağrılır (`disable-model-invocation: true`); kendi kendine hiç çalışmaz ve siz çağırana kadar bağlamınıza hiçbir şey eklemez.

**Gereksinimler:** becerileri destekleyen bir ajan. Ajan alt ajanlar başlatabildiğinde doğrulama en iyi şekilde çalışır; alt ajanlar yoksa kendi bulgularını yeniden kontrol eder ve bunu belirtir.

## Gizlilik

Her şey, ajan oturumunuzun içinde yerel olarak çalışır. Ajan deponuzu, ajan yapılandırmanızı ve oturum günlüklerinizi okur. Denetim geçici bir dizin dışında hiçbir yere yazmaz. Gizli değerler hiçbir zaman yazdırılmaz: ajanının okuduğu bir dosyada bir anahtar ortaya çıkarsa rapor dosyayı ve anahtarı belirtir, değeri değil.

## Değişiklikler

[CHANGELOG.md](CHANGELOG.md) dosyasına bakın.

## Lisans

[MIT](LICENSE)
