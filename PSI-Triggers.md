# PSI Triggers

## For Users

PSI Triggers are automatically downloaded and updated from a master file on Github when you launch your profile session in Mudlet.

If there's a new Psi / updated weapons in the group, you can manually add those weapons via editing the following table in the _Psi Weapon Triggers_ script. For lord, you add both w1 and w2. For hero, just use w1.

`local PSIWeaponLookup = {`
  `["Xanur"] = {w1name = "Xanur's Masamune", w1keyword = "xanur.wield", w2name = "Xanur's Murasame", w2keyword = "xanur.off"},`
`}`

PSI triggers are only created when that particular Psionicist joins your group. If you update the table mid-run and want to make sure they're added, you can run the alias `resetpsi`.

## For Admin

To update master trigger list:
1. Add /update _PsiTriggersExport_
2. Run _lua PSITrigger.ExportPSITriggers()_
3. Upload the new PsiTriggers.lua file to Github