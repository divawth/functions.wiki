vim ~/.bash_profile

# 配置 sublime text 3

`
    {
	"caret_style": "phase",
	"default_encoding": "UTF-8",
	"default_line_ending": "unix",
	"detect_indentation": false,
	"draw_white_space": "all",
	"font_face": "Courier New",
	"font_size": 14.0,
	"highlight_line": true,
	"highlight_modified_tabs": true,
	"ignored_packages":
	[
		""
	],
	"rulers":
	[
		80,
		100
	],
	"tab_size": 4,
	"translate_tabs_to_spaces": true,
	"trim_trailing_white_space_on_save": true
    }
`
# 安装 homebrew（Mac）

`
    ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
`

# 安装 node

`
     brew install nodejs
`

# 安装 nrm（切换源）

`
     npm install -g nrm
`
# 安装 nrm（切换源）

`
     npm install -g nrm
`

# 安装 edp

`
    cnpm install -g edp
`

# 安装 php（前后端分离项目请跳过）

`
    brew install php
`

# 配置 php 的 path（前后端分离项目请跳过

`
   vim ~/.bashrc
   // 在最后粘贴下面的内容
   export PATH=/usr/local/bin:$PATH
`