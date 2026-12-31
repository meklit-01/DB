#	Dataset	                    Data shape	      Storage	         Reason
1	Order       	            Structured	      PostgreSQL	     Fixed fields and numeric values.
2	Dish photograph	            Unstructured	  Object storage     Image has no fixed database field structure.
3	Courier GPS trail	        Semi-structured	  MongoDB	         Location events can have flexible fields.
4	Restaurant opening hours	Structured	      PostgreSQL	     Predictable days and opening/closing times.
5	Support-call recording	    Unstructured	  Object storage     Audio recording is not tabular data.
6	TeleBirr settlement report	Structured	      PostgreSQL	     Payment records have defined fields.
7	Customer addresses	        Structured	      PostgreSQL	     Address information has predictable fields.
8	Scanned CBE slip	        Unstructured	  Object storage     It is a scanned image/document.
9	Delivery status events	    Semi-structured	  MongoDB	         Events may contain different additional information.
10	Menu prices	                Structured	      PostgreSQL	     Prices have fixed fields and numeric values.