# 安装 venv + sphinx + rtd


## 创建虚拟环境

Python 3.x 内置的虚拟环境工具，无需额外安装。

'
python3 -m venv my-venv-for-sphinx-rtd

python3 -m pip install --upgrade pip

pip install --upgrade pip
'

注意：创建的 venv在当前目录下。

------------

uv pip install --upgrade pip

uv add sphinx sphinx-autobuild sphinx_rtd_theme sphinx-design linkify-it-py sphinxcontrib-mermaid myst_parser

## 
'
# my_bashrc 别名
alias my-venv-for-sphinx-rtd='source /home/user/my-venv-for-sphinx-rtd/bin/activate'
'

## sphinx_rtd_theme 安装

https://github.com/readthedocs/sphinx_rtd_theme

'
# html_theme = "sphinx_rtd_theme"
pip install sphinx-rtd-theme
'

'
pip install -U sphinx
sphinx-build --version

pip install -r requirements.txt
'

'
# https://pypi.org/project/myst-parser/
pip install myst-parser
'

pip install -U sphinx sphinx-autobuild sphinx_rtd_theme sphinx-design linkify-it-py sphinxcontrib-mermaid myst_parser

extensions = [
    'sphinx.ext.todo',
    'sphinx.ext.duration',
    'sphinx.ext.doctest',
    'sphinx.ext.autodoc',
    'sphinx.ext.autosummary',
    'sphinx.ext.intersphinx',
    "myst_parser",
    'sphinx_design',
    'sphinxcontrib.mermaid',
    
]

## sphinx.errors.ExtensionError: 无法导入扩展 sphinx_design (exception: No module named 'sphinx_design'
'
# https://pypi.org/project/sphinx_design/
pip install sphinx-design
'
pip install sphinx-design-elements

## sphinx.errors.ExtensionError: 无法导入扩展 sphinxcontrib.mermaid (exception: No module named 'sphinxcontrib.mermaid'
‘
#
pip install sphinxcontrib-mermaid
’

## ModuleNotFoundError: Linkify enabled but not installed.
'
# https://pypi.org/project/linkify-it-py/
pip install linkify-it-py
'

## sphinx
alias mysphinx-autobuild='sphinx-autobuild docs/source docs/_build/html --open-browser --port=8000'
