1. Rename apps/digital_printing to apps/textile

2. Run `git pull` in apps/textile

2. Run in `bench console`
```python
from frappe.installer import remove_from_installed_apps, add_to_installed_apps

remove_from_installed_apps("digital_printing")
add_to_installed_apps("textile")

patch_logs = frappe.get_all("Patch Log", filters={"patch": ["like", "digital_printing.patches.%"]}, fields=['name', 'patch'])
for d in patch_logs:
	updated_patch = d.patch.replace("digital_printing.patches.", "textile.patches.")
	frappe.db.set_value("Patch Log", d.name, "patch", updated_patch)

frappe.db.commit()
```

3. Run `bench setup requirements && bench build && bench migrate`

4. Update Git Remote `git remote set-url upstream git@github.com:ParaLogicTech/textile.git`