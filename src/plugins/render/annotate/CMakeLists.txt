PROJECT( AnnotatePlugin)


INCLUDE_DIRECTORIES(
 ${CMAKE_CURRENT_SOURCE_DIR}
 ${CMAKE_CURRENT_BINARY_DIR}
${marble_SOURCE_DIR}/src/lib/marble/geodata/handlers/kml
${marble_SOURCE_DIR}/src/lib/marble/layers
)

set(annotate_UI
  EditGroundOverlayDialog.ui
  EditPolygonDialog.ui
  EditPolylineDialog.ui
  DownloadOsmDialog.ui
)

set(annotate_SRCS
  AnnotatePlugin.cpp
  AreaAnnotation.cpp
  DownloadOsmDialog.cpp
  EditGroundOverlayDialog.cpp
  EditPolygonDialog.cpp
  NodeItemDelegate.cpp
  EditPolylineDialog.cpp
  GroundOverlayFrame.cpp
  MergingPolygonNodesAnimation.cpp
  MergingPolylineNodesAnimation.cpp
  PlacemarkTextAnnotation.cpp
  PolylineAnnotation.cpp
  PolylineNode.cpp
  SceneGraphicsItem.cpp
  SceneGraphicsTypes.cpp
  NodeModel.cpp

  AnnotatePlugin.h
  AreaAnnotation.h
  DownloadOsmDialog.h
  EditGroundOverlayDialog.h
  EditPolygonDialog.h
  NodeItemDelegate.h
  EditPolylineDialog.h
  GroundOverlayFrame.h
  MergingPolygonNodesAnimation.h
  MergingPolylineNodesAnimation.h
  PlacemarkTextAnnotation.h
  PolylineAnnotation.h
  PolylineNode.h
  SceneGraphicsItem.h
  SceneGraphicsTypes.h
  NodeModel.h
)

qt_wrap_ui(annotate_SRCS ${annotate_UI})

marble_add_plugin( AnnotatePlugin ${annotate_SRCS})

get_property(
    dirs
    DIRECTORY
    PROPERTY INCLUDE_DIRECTORIES
)

message( STATUS "" )
message( STATUS "===== Annotate include dirs =====" )

foreach( dir IN LISTS dirs )
    message( STATUS "${dir}" )
endforeach()

message( STATUS "=================================" )
message( STATUS "" )
