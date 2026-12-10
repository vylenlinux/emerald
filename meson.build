project('emerald', 'c', version: files('meson.version'))

PREFIX = get_option('prefix')
SYSCONFDIR = get_option('sysconfdir')
BINDIR = join_paths(PREFIX, get_option('bindir'))
LOCALSTATEDIR = get_option('localstatedir')
LIBDIR = join_paths(PREFIX, get_option('libdir'))

project_name = meson.project_name()
project_version = meson.project_version()

conf_data = configuration_data()
conf_data.set('SYSCONFDIR', SYSCONFDIR)
conf_data.set('LIBDIR', LIBDIR)
conf_data.set('PORTS_DIR', get_option('ports-dir'))
conf_data.set('CACHE_DIR', get_option('cache-dir'))
conf_data.set('STATE_DIR', get_option('state-dir'))
conf_data.set('PROJECT_NAME', project_name)
conf_data.set('PROJECT_VERSION', project_version)
conf_data.set('BUILD_SCRIPT', 'build.eme')
conf_data.set('CHECKSUMS_FILE', '.checksums')
conf_data.set('PKGFILES_FILE', '.pkgfiles')
conf_data.set('EPKGNEW_EXT', 'epkgnew')
conf_data.set('SEARCH_DIRS', get_option('search-dirs'))

subdir('completions')
subdir('data')
subdir('man')
subdir('src')

empty_dirs = [
    [join_paths(SYSCONFDIR, 'revdep.d'), 'rwxr-xr-x'],
    [join_paths(LIBDIR, 'revdep.d'), 'rwxr-xr-x'],
    [join_paths(get_option('cache-dir'), 'packages'), 'rwxrwxrwx'],
    [join_paths(get_option('cache-dir'), 'sources'), 'rwxrwxrwx'],
    [join_paths(get_option('cache-dir'), 'work'), 'rwxrwxrwx'],
    [join_paths(get_option('cache-dir'), 'cache'), 'rwxrwxrwx'],
    [get_option('ports-dir'), 'rwxr-xr-x']
]

foreach empty_dir: empty_dirs
    install_emptydir(empty_dir[0], install_mode: empty_dir[1])
endforeach
