project('emerald', 'c', version: files('meson.version'))

project_name = meson.project_name()
project_version = meson.project_version()

PREFIX = get_option('prefix')
SYSCONFDIR = get_option('sysconfdir')
BINDIR = join_paths(PREFIX, get_option('bindir'))
LOCALSTATEDIR = get_option('localstatedir')
LIBDIR = join_paths(PREFIX, get_option('libdir'))
PORTS_DIR = join_paths(PREFIX, 'ports')
CACHE_DIR = join_paths(get_option('localstatedir'), 'cache', project_name)

conf_data = configuration_data()
conf_data.set('SYSCONFDIR', SYSCONFDIR)
conf_data.set('LIBDIR', LIBDIR)
conf_data.set('PORTS_DIR', PORTS_DIR)
conf_data.set('CACHE_DIR', CACHE_DIR)
conf_data.set('STATE_DIR', join_paths(get_option('sharedstatedir'), project_name))
conf_data.set('PROJECT_NAME', project_name)
conf_data.set('PROJECT_VERSION', project_version)
conf_data.set('BUILD_SCRIPT', 'build.eme')
conf_data.set('CHECKSUMS_FILE', '.checksums')
conf_data.set('PKGFILES_FILE', '.pkgfiles')
conf_data.set('EPKGNEW_EXT', '.epkgnew')

subdir('completions')
subdir('data')
subdir('man')
subdir('src')

empty_dirs = [
    [join_paths(SYSCONFDIR, 'revdep.d'), 'rwxr-xr-x'],
    [join_paths(LIBDIR, 'revdep.d'), 'rwxr-xr-x'],
    [join_paths(CACHE_DIR, 'packages'), 'rwxrwxrwx'],
    [join_paths(CACHE_DIR, 'sources'), 'rwxrwxrwx'],
    [join_paths(CACHE_DIR, 'work'), 'rwxrwxrwx'],
    [join_paths(CACHE_DIR, 'cache'), 'rwxrwxrwx'],
    [PORTS_DIR, 'rwxr-xr-x']
]

foreach empty_dir: empty_dirs
    install_emptydir(empty_dir[0], install_mode: empty_dir[1])
endforeach
