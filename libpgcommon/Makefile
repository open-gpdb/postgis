# **********************************************************************
# *
# * PostGIS - Spatial Types for PostgreSQL
# * http://postgis.net
# * Copyright 2008 Mark Cave-Ayland
# * Modifications Copyright (c) 2017 - Present Pivotal Software, Inc. All Rights Reserved.
# *
# * This is free software; you can redistribute and/or modify it under
# * the terms of the GNU General Public Licence. See the COPYING file.
# *
# **********************************************************************

CC=gcc
CFLAGS=-I../liblwgeom -g -O2 -fstack-protector-strong -Wformat -Werror=format-security -I/usr/local/gpdb/include/postgresql/server   -fPIC -DPIC  -Wall -Wmissing-prototypes 
LDFLAGS= 

NUMERICFLAGS= -ffloat-store

YACC=bison -y
LEX=flex

# Standalone COMMON objects
SA_OBJS = \
	gserialized_gist.o \
	libsrid.o \
	lwgeom_transform.o \
	lwgeom_cache.o \
	lwgeom_pg.o


SA_HEADERS = \
	lwgeom_pg.h \
	libsrid.h \
	lwgeom_transform.h \
	lwgeom_cache.h \
	gserialized_gist.h \
	pgsql_compat.h

all: libpgcommon.a

# nothing to install or uninstall
install uninstall:

libpgcommon.a: $(SA_OBJS) $(SA_HEADERS)
	ar rs libpgcommon.a $(SA_OBJS)

maintainer-clean: clean

clean:
	$(MAKE) -C cunit clean
	rm -f $(SA_OBJS)
	rm -f $(NM_OBJS)
	rm -f libpgcommon.a

distclean: clean
	$(MAKE) -C cunit distclean
	rm -f Makefile

check: libpgcommon.a
	$(MAKE) -C cunit check

# Command to build each of the .o files
$(SA_OBJS): %.o: %.c
	$(CC) $(CPPFLAGS) $(CFLAGS) -c -o $@ $<

$(SA_OBJS): ../postgis_config.h

