The Rsync library is also available in the NuGet repository under the name OvermindRsync by Overmind

Usage example :

            File.WriteAllText(_oldFilePath, "Hello, I'm an old file");
            File.WriteAllText(_newFilePath, "Hello, I'm a new file.");


            //Generate Signature file (a rolling hash that is used to generate the delta file from the target file)
            RsyncInterface.GenerateSignature(_oldFilePath, _signatureFilePath);

            //Generate Delta file (the "instructions" of how to update the old file into the target one)
            RsyncInterface.GenerateDelta(_signatureFilePath, _newFilePath, _deltaFilePath);

            //Patch old file into target file
            RsyncInterface.PatchFile(_oldFilePath, _deltaFilePath, _patchedFilePath);

