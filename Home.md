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