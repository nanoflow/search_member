====== Search Member ======

Version 3.0.0
Plugin for Admidio v6.0+ (uses the Admidio 6 plugin system)

==== Description ====
This plugin adds a widget to the overview page. It provides a search field to search for members of
the organisation. It is available to all logged in users. Roles that should be included in the search
can be restricted in the plugin preferences, otherwise it searches all members in the database. The
search results are shown as links to the user profile. You can specify if you want to show first
and/or last name or the login name.

If your organisation has members across multiple cities, you can include the city in the search.

{{:en:plugins:search_member_screenshot.png?400|}}

==== Download ====
The plugin is available at [[https://github.com/nanoflow/search_member]]

==== Installation ====
This plugin uses the Admidio 6 plugin system. Deploy this directory as
plugins/search_member/ below your Admidio installation, then install and enable it from
*Administration → Extensions*. All preferences, including the ones a version before 3.0.0 kept in
config.php, are then edited on the plugin's own preferences panel; a config.php from a previous
installation is picked up automatically once when the plugin is updated.

==== Update from version 2 (Admidio 5.x) ====
The update happens in two steps, and the settings of the old config.php are carried over
automatically:

  - First update Admidio itself to 6.0. Its update moves adm_plugins/search_member, with the
    config.php, to plugins/search_member.
  - Then open *Administration → Extensions* and install the new version of this plugin, by
    uploading its package or taking it from the plugin store. The plugin manager carries the
    config.php of the old version over, and installing the plugin takes its settings into the
    preferences of every organisation of the installation. From then on, edit the settings on
    the plugin's own preferences panel; the old config.php is no longer read and is removed
    after the settings were taken over.

An installation without a config.php keeps the default settings. If you replace the files of
the plugin by hand instead of using the plugin manager, the same takeover happens: leave the
config.php in the plugin folder and install the plugin afterwards.

==== Contribution ====
Contributions and feature requests are welcome
