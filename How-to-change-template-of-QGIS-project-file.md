# How to change template of QGIS project file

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

## 5. Copy and replace QGIS project template

## 6. Make sub branch and commit you changes
It is not good to push your changes directly to `master` branch in order to avoid any mistakes. We can create new branch and commit changes.

```bash
git checkout -b {new branch name}
git add .
git commit -m "{your comment}"
```

- {new branch name}: please decide a simple branch name. eg, `add-industrial-layer` if we add new layer of industrial
- {your comment}: please describe briefly what you changed. eg, `added new industrial layer in QGIS project template`

## 7. Push you changes to Github repository
Once you committed your changed in new branch, you can push it to Github repository now.

```
git push origin {new branch name}
```

## 8. Make pull request to `master` branch

## 9. Merge pull request after reviewing

## 10. Download the merged source code to you computer

## 11. Generate QField package now

DONE!!