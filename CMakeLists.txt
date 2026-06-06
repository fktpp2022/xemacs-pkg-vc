# vc - Version Control for Free systems.
cmake_minimum_required(VERSION 3.16)

if(NOT DEFINED XEMACS_PKG_INSTALL_PREFIX)
  project(xemacs-pkg-vc VERSION 1.50 LANGUAGES NONE)
  list(APPEND CMAKE_MODULE_PATH "${CMAKE_CURRENT_SOURCE_DIR}/../../cmake")
  find_package(XEmacs REQUIRED)
  include(XEmacsPackage)
  set(XEMACS_PKG_INSTALL_PREFIX "share/xemacs/xemacs-packages")
  set(XEMACS_PKG_SOURCE_DIR_vc "${CMAKE_CURRENT_SOURCE_DIR}" CACHE INTERNAL "")
endif()

xemacs_add_package(
  NAME vc
  VERSION 1.50
  PKG_TYPE regular
  CATEGORY standard
  REQUIRES dired xemacs-base mail-lib ediff sh-script pcl-cvs tramp
    prog-modes elib edebug gnus
  MAINTAINER "XEmacs Development Team <xemacs-beta@xemacs.org>"

  ELCS
    vc-hooks.elc vc.elc vc-arch.elc vc-cvs.elc vc-git.elc vc-mcvs.elc
    vc-rcs.elc vc-sccs.elc vc-svn.elc mercurial.elc vc-xemacs.elc
    log-edit.elc
)
