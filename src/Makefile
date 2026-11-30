PYTHON    := python3
VENV      := venv
PIP       := $(VENV)/bin/pip
PYTEST    := $(VENV)/bin/pytest
PYTHON_BIN := $(VENV)/bin/python
BUILD     := build
DIST      := dist
DOCS      := docs
VERSION   := 1.0.0

INFO_TEXI     := $(DOCS)/maze.texi
INFO_HTML_DIR := $(DOCS)/html
INFO_FILE     := $(DOCS)/maze.info

.PHONY: all install uninstall clean dvi dist tests run

all: install

$(VENV)/bin/python:
	$(PYTHON) -m venv $(VENV)

install: $(VENV)/bin/python req.txt
	$(PIP) install --upgrade pip
	$(PIP) install -r req.txt

uninstall:
	$(PIP) uninstall -y -r req.txt

run:
	$(PYTHON_BIN) main.py

tests: install
	$(PYTHON_BIN) -m pytest tests/ -v \
		--cov=models \
		--cov-report=term-missing \
		--cov-report=html

dvi:
	@which texi2any > /dev/null 2>&1 || { \
		exit 1; \
	}
	@test -f $(INFO_TEXI) || { echo "Нет $(INFO_TEXI)"; exit 1; }
	@mkdir -p $(INFO_HTML_DIR)
	texi2any --html --no-split $(INFO_TEXI) -o $(INFO_HTML_DIR)/
	@echo "HTML: $(INFO_HTML_DIR)/index.html"

clean:
	rm -rf $(BUILD) $(DIST)
	rm -rf htmlcov .coverage .pytest_cache
	rm -rf $(INFO_HTML_DIR) $(INFO_FILE)

dist: clean
	@mkdir -p $(DIST)
	tar czf $(DIST)/maze-$(VERSION).tar.gz \
		--exclude='$(VENV)' \
		--exclude='$(DIST)' \
		--exclude='__pycache__' \
		--exclude='*.pyc' \
		--exclude='htmlcov' \
		--exclude='.pytest_cache' \
		--exclude='$(INFO_HTML_DIR)' \
		--exclude='$(INFO_FILE)' \
		main.py models view controller tests docs \
		Makefile req.txt
	@echo "Архив: $(DIST)/maze-$(VERSION).tar.gz"