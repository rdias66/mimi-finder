# Research: mounting a tracker on Mimi

Ticket: #6. Question: how do I attach a tracker to a 15 kg dog so a smart dog can't remove it, chew it or scratch it off, and what size and weight are safe?

Researched 2026-12-14. Each claim cites its source. **[uncertain]** marks claims that no primary source states. They are my reasoning, or come from secondary or marketing sources. The fit test should check them.

## Criteria

From the map (#1): **small and secure on the dog** comes first. Next is a report at least every minute when away, which means the GPS and cellular antenna need a view of the sky. Then battery life, budget (~R$300) and little or no soldering, with a service-printed or ready-made case. Mimi is smart and will try to remove the tracker, so it gets tested with a dummy first.

## 1. Size and weight

| Source | What it says | Applied to Mimi (15 kg) |
|---|---|---|
| Wilson et al. 2021, *Proc. R. Soc. B* 288:20212005, doi:10.1098/rspb.2021.2005 ([record](https://kops.uni-konstanz.de/entities/publication/fecdf087-c772-4015-b202-bbed6506d6a2/full)) | The traditional limit is 3% of body mass. It ignores movement forces. In carnivores, 3% tags exerted forces "equivalent to 4-19% of carrier body mass" while moving. Corrected limits are 1.6-2.98% depending on lifestyle. | Active animal at 1.6% → **≤240 g** |
| Wildlife-research rule of thumb (3-5%), as reported in Wilson et al. above and in a 2015 cat collar study ([Wildlife Research WR14160](https://complete.bioone.org/journals/wildlife-research/volume-41/issue-7/WR14160/Weighed-down-by-science--do-collar-mounted-devices-affect/10.1071/WR14160.full)). The cat study recommends ≤2% for cats. I read only the abstract and summary. **[uncertain: full text not read]** | 3-5%; ≤2% for cats | 300-750 g |
| Tractive (manufacturer), DOG 6: 39 g, 71×29×17 mm, IP68, for dogs from about 4 kg ([Tractive help centre / product pages](https://help.tractive.com/hc/en-us/articles/38515394267026-DOG-6-XL-Adventure-Edition-Frequently-Asked-Questions), [zooplus listing](https://www.zooplus.com/shop/dogs/technology/trackers/2122872)) | The implied ratio is about 1% at the minimum dog weight. The DOG 6 XL weighs 100 g and is recommended for dogs of 25 kg or more, which is 0.4%. | At 1% → **≤150 g** |

The pet-blog "3-5% of body weight for collar and accessories" figure has no primary source behind it. I didn't use it.

**Finding:** for Mimi, weight is not the binding constraint. Even the strictest figure (1.6%, about 240 g) is far above what a small tracker weighs. The established maker's own ratio of about 1% gives a practical ceiling of **about 150 g for the device plus its mount**. Aim for **≤80 g and roughly the size of a Tractive DOG 6 (about 70×30×20 mm)** so the tracker stays small and hard to grab. Bulk and protrusion are what count for snagging and paws. **[uncertain: no source gives a size limit; this target is set from the commercial reference device]**

## 2. Mount options

| Option | Removal by Mimi | Chew / scratch exposure | Snag / safety | Sky view (GPS) | DIY fit (budget, no soldering) |
|---|---|---|---|---|---|
| **Collar pouch** (fabric/silicone sleeve, e.g. ROGZ pouch for Tractive, fits straps ≤4 cm, per [Tractive help centre](https://help.tractive.com/hc/en-us/articles/15037870859666-How-to-use-the-ROGZ-Tracker-Pouch)) | Medium: depends on the pouch closure **[uncertain]** | Fabric is chewable by other dogs in play **[uncertain]** | Low profile | Good if it sits on top of the neck | Easy; holds any case |
| **Clip-on mount** (rubber or metal clips, how Tractive, PetSafe and Fi work). The tracker must "not wiggle", and PetSafe warns that straps wider than 1 in may let it fall off ([PetSafe support](https://support.petsafe.net/articles/how-to-attach-and-remove-my-petsafe-gps-dog-tracker-from-a-collar-or-harness/)) | **Weakest**: made to be removed by hand, and a clip can be levered off **[uncertain]** | The case is exposed | Low profile | Good | Easy |
| **Case bolted or riveted through the collar** (strap passes through slots in the case, or screws/rivets go through the webbing, like Garmin Alpha/TT collars where the device and strap are one unit ([Garmin fitting guide](https://www8.garmin.com/manuals/webhelp/GUID-AA041605-DE53-4A18-B076-5DCB8D4F9007/EN-US/GUID-465DC3B8-A04B-4CB4-AA75-B60C6026B2AA.html))) | **Strongest**: nothing to unclip; only the buckle opens | The case is exposed, so it needs a tough material | Low profile if the case is flat | Good: Garmin specifies "GPS antenna facing up … around the middle of the dog's neck" | Needs a case with strap slots, which is a simple print; buy a cheap 25 mm collar to sacrifice |
| **Tracker built into the collar** (Fi Series 3: module in a 1-in collar, IP68/IP66K per [Fi support](https://support.tryfi.com/hc/en-us/articles/360021903494-Compare-Fi-collar-to-other-pet-trackers)) | Strong | Same as bolted | Same | Good | Only by buying a product; Fi's server can't be self-hosted **[uncertain]** |
| **Harness mount, between the shoulder blades** (pocket or bolted plate) | Strong; the harness is harder to slip than a collar **[uncertain]** | The back is the spot hardest for the dog to reach with mouth or hind paws **[uncertain: no source found]** | Harness takes neck strain off ([PetMD](https://petmd.com/dog/care/5-ways-collars-can-harm-your-dog)), but straps can still snag. Unsafe all-day chafing **[uncertain]** | **Best**: flat on the back, facing the sky ([Tractive: "pointed toward the sky … if the harness has a pocket, you can slip the tracker inside"](https://tractive.com/blog/en/good-to-know/how-to-put-on-a-dog-harness)) | Easy; a hunting-dog "tracker harness" with a shoulder pocket exists ([Karkkainen Tracker Sisu](https://www.karkkainen.com/en/tracker-sisu-harness)) |

## 3. Anti-chew and anti-scratch positions

- A dog can't bite its own collar while wearing it. On the dog, the risks are **hind-paw scratching** at the neck, **rubbing** against furniture, and **other dogs' teeth** in play. AKC reports a puppy that died after another dog's jaw caught in its collar ([AKC](https://www.akc.org/expert-advice/training/collar-dangers/)). Chewing a tracker happens mostly **when it is off the dog**, so store and charge it out of reach. **[uncertain: inference; no source studies tracker chewing]**
- **Top of the neck** (back of the neck): this is where the makers want the antenna (Garmin: GPS antenna facing up; Tractive: pointed toward the sky). It is also harder for the dog to see and paw than the throat. **[uncertain on the paw part]**
- **Between the shoulder blades on a harness**: no primary source rates it for chew resistance. It is the most sky-facing spot. A pocket with a zip or velcro may invite a determined dog to fiddle **[uncertain]**. Prefer a plate bolted to the harness over a pocket.
- Fit stops rotation. Garmin: "should not be able to rotate or slide on the dog's neck." A rotating collar puts the tracker under the chin, where it loses the sky and is easy to paw.
- Flat surfaces with rounded edges and no protruding tabs leave teeth and claws nothing to catch. **[uncertain: design reasoning]**

## 4. Enclosure: water resistance and materials

IP code (IEC 60529, as summarised on [Wikipedia: IP code](https://en.wikipedia.org/wiki/IP_code); I could not reach the IEC page):

| Digit | Meaning |
|---|---|
| 1st = 6 | Dust-tight (vacuum test) |
| 2nd = 5 | Water jets: 6.3 mm nozzle, 12.5 L/min, ≥3 min |
| 2nd = 6 | Powerful jets: 12.5 mm nozzle, 100 L/min |
| 2nd = 7 | Immersion: 1 m for 30 min |
| 2nd = 8 | Continuous immersion beyond 1 m, conditions set by the manufacturer |

"A device compliant with IPX7 … is not necessarily compliant with IPX5 or IPX6", so a device meeting both must be dual-coded, e.g. IPX5/IPX7.

**Target: IP67 at minimum, ideally dual-coded for jets (IP65/IP67 or better).** Rain, puddles and a hose-down are jets and splashes, while a dunk in a river or pond is immersion. Tractive and Fi both claim IP68, and Fi also claims IP66K, so that is the bar for bought trackers. A self-built case won't be certified. Test it yourself: submerge it at 1 m for 30 min, then spray it with a hose, both with a paper towel inside before any electronics go in. **[uncertain: home test, not the standard procedure]**

Materials **[uncertain: no primary source compares chew resistance; general material properties]**:
- Service-printed **PA12 nylon (MJF/SLS)** or **PETG/ASA**, rather than PLA (brittle, softens in a hot car). MJF nylon is slightly porous: seal it, or rely on an inner gasket rather than on the shell.
- Make it waterproof with an **O-ring or gasket lid** plus screws, or pot the electronics. Seal the USB-C charge port with a silicone plug, or use pogo/magnetic contacts as Tractive and PetSafe do (PetSafe's mount leaves "the charging contacts … visible and uncovered").
- Use stainless-steel screws/rivets and a strap the case is threaded onto, so the hardware isn't the weakest point.

## 5. Breakaway vs non-breakaway collar

- **Safety case for breakaway:** a vet in PetMD recommends breakaway collars, which "come apart when pressure is put on the buckle" and have prevented many potentially fatal injuries ([PetMD](https://petmd.com/dog/care/5-ways-collars-can-harm-your-dog)). AKC reports strangulation deaths from collars snagging on decks, fences and crates, and from another dog's jaw ([AKC](https://www.akc.org/expert-advice/training/collar-dangers/)). Both sources are secondary journalism quoting vets; I found no veterinary-body guidance. **[uncertain]**
- **How breakaway works on walks:** PetSafe KeepSafe has two D-rings. Clipping the leash through both "prevents the buckle from breaking away" ([PetSafe product page](https://petsafe.com/product/keepsafe-collar)).
- **The trade-off:** a breakaway collar comes off exactly when Mimi is unsupervised, snagged or wrestling, which is when the tracker matters most. The tracker stays with the collar, not the dog. A smart dog may also learn to snag it off deliberately **[uncertain]**. A non-breakaway collar keeps the tracker on but carries the snag risk.
- **Mitigations:** fit snugly (PetMD: one finger fits; a whole hand is too loose; check it lying down too). Nothing should dangle, so no hanging tags. Keep her microchipped in case the collar comes off (PetMD). For skin, PetMD suggests rotating collars and going collar-free at night. Garmin requires 8 h off in 24 for its *contact-point* training collars; that doesn't apply directly to a smooth tracker.

## 6. Weight-matched dummy for the fit test

No primary source covers this, so the method below is mine. **[uncertain]**

1. Print or make a box with the **same outer dimensions and mount** as the planned case: same strap slots, bolts or clip. A cheap PLA print is fine for the dummy.
2. Weigh it on a kitchen scale. Fill it with coins, fishing sinkers or washers set in hot glue or epoxy until it matches the planned device weight within ±5 g. Use the heaviest candidate (e.g. 60-80 g) so the test is conservative.
3. Mount it exactly as planned: top of the neck, or between the shoulder blades on a harness, on the collar/harness Mimi will wear.
4. Test in stages: supervised indoors (1 h), then a walk, then a full day, then 3-7 days of normal life including play with other dogs and rain. Log scratching or pawing at it, rubbing, attempts to remove it, whether it rotates or slides (Garmin's criterion), and the skin under it each evening. Also check she eats and drinks normally (Garmin).
5. Pass: it is still on and in place, has not rotated under the chin, shows no tooth or claw marks that would breach a real case, causes no skin redness, and leaves her behaviour normal after day 2-3.

## Recommendation

**A flat, rounded case bolted or threaded onto a ~25 mm nylon collar, sitting on top of the neck, fitted snug (one finger).** Use a sealed IP67-target case in PA12 or PETG with an O-ring and covered charge contacts. Keep it at **≤80 g and about 70×30×20 mm**, Tractive DOG 6 class.

What decided it:
- **Small and secure:** with no clip to lever off, removal is limited to the buckle.
- **Sky view:** the makers' recommended orientation.
- **Daily wear:** a collar can stay on all day, while an all-day harness is less comfortable **[uncertain]**.
- **DIY:** this is the cheapest and simplest option to print.

**Runner-up: a harness mount between the shoulder blades** (bolted plate, not a pocket). Choose it if the dummy test shows Mimi gets at the collar: she scratches it off, rotates it, slips the collar, or another dog chews it. It also wins if the collar position degrades GPS fixes in the field.

**Open decision for the owner: breakaway or not.** The research can't settle it: breakaway protects against strangulation, and non-breakaway keeps the tracker on during an escape. One middle path is a breakaway collar with the leash clipped through both rings on walks, accepting that the tracker may be lost in a snag. The tracker's last position report would still lead you to the collar. Try both buckles in the dummy test.
