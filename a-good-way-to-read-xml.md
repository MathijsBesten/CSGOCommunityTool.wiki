            List<string> variables = new List<string>();
            string webPageURL = url;
            XmlTextReader reader = new XmlTextReader(webPageURL);

            while (reader.Read())
            {
                if (reader.Value.Contains("\n") || reader.Value.Contains("\t"))
                {

                }
                else if (reader.Value == "")
                {

                }
                else
                {
                    variables.Add(reader.Value);
                }
            }
            Console.WriteLine("");