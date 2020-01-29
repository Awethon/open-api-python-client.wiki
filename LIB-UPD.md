1) openapi-generator generate -i https://tinkoffcreditsystems.github.io/invest-openapi/swagger-ui/swagger.yaml -g python --package-name openapi_genclient

2) python3 setup.py sdist bdist_wheel
python2 setup.py sdist bdist_wheel

3) python3 -m twine upload --repository-url https://test.pypi.org/legacy/ dist/*