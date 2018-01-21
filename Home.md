## Transform XSD to eCore and GenModel
1. In Eclipse: File -> New -> Project...
1. Select Eclipse Modeling Framework -> EMF Project
1. Specify project name
1. In window "Select a Model Importer" choose "XML Schema"

## Move GenModel from one project to the other
1. Open `.genmodel` file and edit root element attribute `modelDirectory`. It should contain something like `{projectRootDir}/emf-gen`

## BPMN example

    class Main {
        def static void main(String[] args) {
            val f = new Bpmn2ResourceFactoryImpl
            //val f = new Bpmn2XMIResourceFactoryImpl
            val p = Bpmn2Package.eINSTANCE
            Resource.Factory.Registry.INSTANCE.extensionToFactoryMap.put(“bpmn”, f)
            val rs = new ResourceSetImpl
            val r = rs.getResource(URI.createURI(“SampleProcess.bpmn”),true)
            r.load(null)
            println(”’
                «FOR c : r.contents»
                «IF c instanceof DocumentRoot»
                «IF c.definitions != null»
                «c.definitions.rootElements»
                «ENDIF»
                «ENDIF»
                «ENDFOR»
            ”’)
        }
    }