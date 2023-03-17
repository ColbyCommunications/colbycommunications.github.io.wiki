## Integrating Material Icons with Elementor

Elementor has a Custom Icons upload feature that we'll be using to upload our standard icon set.

Note: In order for this to work, the site's wp-config.php file needs to contain these lines:

```markup
define( 'WP_TEMP_DIR', '/app/web/wp-content/uploads/tmp/');
define('FS_METHOD', 'direct');
```

Unfortunately, this is a multistep process. I'll leave the final files as downloads at the end for convenience.

1. Clone Material Icons [git repo](https://github.com/google/material-design-icons/) to your local
2. Make a folder called "final\_material\_icons" in the same directory as git repo
3. Place the move\_material\_svgs.sh into the same directory as git repo and run via `.\move_material_svgs.sh`
4. Go to [https://icomoon.io/app/](https://icomoon.io/app/) and click "Import Icons" in the upper right
5. Select all svgs in "final\_material\_icons" and import
6. Click to select all

![](https://drive.google.com/uc?export=view&id=12KrYugSrEhocQopLqJUXcTPW7habQyoz)

1. Click "Generate Font" in lower right
2. Click cog icon and make sure it looks like:

![](https://drive.google.com/uc?export=view&id=1pKBttl9Ia9_7vqp5zkVOI9__nxB6VfN9)

1. Click Download"
2. Go to Elementor site and into `wp/wp-admin/edit.php?post_type=elementor_icons`
3. Click "Create New"
4. Upload new icon set previously downloaded from Icomoon

Look [here](https://github.com/ColbyCommunications/move-material-icons) for the move_material_svgs.sh script.

## Find/Replace on a Large File with sed
`sed -i'' -e 's/https:\/\/[URL to be replaced]/https:\/\/[new URL]/g' sql_file.sql`