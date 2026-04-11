PORTNAME=	odbc
DISTVERSION=	1.6.4.1
CATEGORIES=	databases
DISTNAME=	${PORTNAME}_${DISTVERSION}

MAINTAINER=	chris.longros@gmail.com
COMMENT=	DBI-compatible interface to ODBC databases
WWW=		https://cran.r-project.org/package=odbc

LICENSE=	MIT

LIB_DEPENDS=	libodbc.so:databases/unixODBC
RUN_DEPENDS=	R-cran-bit64>0:devel/R-cran-bit64 \
		R-cran-blob>=1.2.0:devel/R-cran-blob \
		R-cran-cli>0:devel/R-cran-cli \
		R-cran-DBI>=1.0.0:databases/R-cran-DBI \
		R-cran-hms>0:devel/R-cran-hms \
		R-cran-lifecycle>0:devel/R-cran-lifecycle \
		R-cran-Rcpp>=0.12.11:devel/R-cran-Rcpp \
		R-cran-rlang>=1.1.0:devel/R-cran-rlang
TEST_DEPENDS=	R-cran-covr>0:devel/R-cran-covr \
		R-cran-httr2>0:www/R-cran-httr2 \
		R-cran-knitr>0:print/R-cran-knitr \
		R-cran-magrittr>0:devel/R-cran-magrittr \
		R-cran-rmarkdown>0:textproc/R-cran-rmarkdown \
		R-cran-RSQLite>0:databases/R-cran-RSQLite \
		R-cran-testthat>=3.0.0:devel/R-cran-testthat \
		R-cran-tibble>0:devel/R-cran-tibble \
		R-cran-withr>0:devel/R-cran-withr

USES=		cran:auto-plist,compiles gmake

.include <bsd.port.mk>
