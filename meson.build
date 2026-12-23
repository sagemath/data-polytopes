project('polytope-databases', version: '20170220.2', meson_version: '>=1.13.0')

python = import('python').find_installation(pure: true)
python.install_sources(
  'src/polytope_databases/__init__.py',
  subdir: 'polytope_databases',
)
install_subdir(
  'src/polytope_databases/data',
  install_dir: python.get_install_dir() / 'polytope_databases',
)
