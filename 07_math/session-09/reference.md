mkdir -p "$APPDATA/pip" && cat <<EOF > "$APPDATA/pip/pip.ini"
[global]
trusted-host = pypi.org
               pypi.python.org
               files.pythonhosted.org
EOF