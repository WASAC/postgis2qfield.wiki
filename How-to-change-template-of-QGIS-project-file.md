## 1. Structure of Project folder

Template of QGIS project is managed under `template` folder. Python script will copy QGIS project from `template` folder and create completed package each district.

If you want to change any styling and layer configuration, you need to change QGIS project file under `template`.

```
.
├── LICENSE
├── README.md
├── common -> python source code
├── layers -> python source code
├── postgis2qfield.py -> main python source code
├── requirements.txt -> manages python package used.
├── run_postgis2qfield.bat -> bat file for windows
├── run_postgis2qfield.sh -> script file for unix
├── template -> QGIS project template is under here.
    ├── images -> manages all icons used in QGIS project
    │   ├── handpump_abandoned.svg
    │   ├── (skip)
    │   └── watersource_partialyfunctional.svg
    ├── template_gis_database.gpkg -> template of geopackage
    ├── water_network_for_qfield.qgs -> template of QGIS project
    └── water_network_for_qfield.qgs.cfg -> template of Lizmap (you can ignore this currently)
```

## 2. Download the latest source code in your computer

```bash
cd postgis2qfield
git checkout master
git pull origin master
```

## 3. Generate QField package by using the latest source code

Before generating it, please make sure your database settings are correct on `run_postgis2qfield.bat` or `run_postgis2qfield.sh`.
```
python postgis2qfield.py -d your_database -H localhost -p 5432 -u postgres -w your_password
```

Then, double-click `run_postgis2qfield.bat` file as usual to generate QField packages.

## 4. Edit QGIS project for one of district

In this case, we are going to use `51_Rwamagana_20200812_090957.zip`. Please extract zip file, then open `QGIS project file`.

![image](https://user-images.githubusercontent.com/2639701/90241949-0976cd80-de67-11ea-9204-f6797c8bd0fd.png)

If the above dialog appeared, please click `Keep Unavailable Layers`.

Change styling of layers for your needs.

## 5. Copy and replace QGIS project template

After editing QGIS project, follow below steps.

- copy `water_network_for_qfield_Rwamagana.qgs` file to `template` folder.
- delete `water_network_for_qfield.qgs`
- rename `water_network_for_qfield_Rwamagana.qgs` to be `water_network_for_qfield.qgs` again.

When you added or modified icons under `images`, please do not forget to overwrite the same images folder under template.

## 6. Generate QField package now

Now you can generate QField package by using new template, then confirm all of your changes are reflected well. If it is not expected, you can repeat the process of editing QGIS project file.

If all of stying is okay, go to next step.

## 7. Make sub branch and commit you changes
It is not good to push your changes directly to `master` branch in order to avoid any mistakes. We can create new branch and commit changes.

```bash
git checkout -b {new branch name}
git add .
git commit -m "{your comment}"
```

- {new branch name}: please decide a simple branch name. eg, `add-industrial-layer` if we add new layer of industrial
- {your comment}: please describe briefly what you changed. eg, `added new industrial layer in QGIS project template`

## 8. Push you changes to Github repository
Once you committed your changed in new branch, you can push it to Github repository now.

```
git push origin {new branch name}
```

## 9. Make pull request to `master` branch

## 10. Merge pull request after reviewing

## 11. Download the merged source code to you computer


DONE!!